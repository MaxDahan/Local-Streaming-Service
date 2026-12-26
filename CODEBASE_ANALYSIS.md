# MaxiStreams Codebase Analysis

## Overview
MaxiStreams is a streaming application with:
- Python backend server (`start_server.py`) handling media streaming and APIs
- HTML5 frontend (`index.html`) with live channels and on-demand browsing
- JSON configuration (`channels.json`) defining channel structure

---

## 1. EPISODE TITLE FORMATTING

### Location: `/home/maxime/Streaming/src/index.html` Lines 7210-7227

```javascript
function formatEpisodeTitle(name, type="file"){
  if(!name) return "";

  const base = type === "file" ? name.replace(/\.[^.]+$/, "") : name;
  const normalized = base
    .replace(/[._]+/g, " ")
    .replace(/\s+/g, " ")
    .trim();

  const match = normalized.match(/\b(?:S\d{1,2}E\d{1,2}(?:\s*[-–]\s*E?\d{1,2})?|\d{1,2}x\d{1,2}(?:\s*[-–]\s*\d{1,2})?)\b/i);
  if(match && match.index !== undefined){
    let cleaned = normalized
      .slice(match.index)
      .replace(/^[\s\-–_:]+/, "")
      .replace(/\s*[-–]\s*/g, " - ")
      .trim();

    cleaned = cleaned.replace(
      /^(?:S\d{1,2}E(\d{1,2})(?:\s*[-–]\s*E?\d{1,2})?|(\d{1,2})x(\d{1,2})(?:\s*[-–]\s*\d{1,2})?)\b/i,
      (_, epFromSeason, _seasonNum, epFromX) => `E${(epFromSeason || epFromX || "").replace(/^E/i, "")}`
    );

    return cleaned.replace(/\s*[-–]\s*/g, " - ").trim();
  }

  return normalized;
}
```

### Current Behavior
- Removes file extensions
- Normalizes spaces and separators
- **Issue**: Episode ranges like `S01E19-20` are converted to just `E19` (losing the range)
- **Regex problem**: The substitution on line 7220-7225 only captures the first episode number

### Used By
- `formatDisplayPath()` (line 7251): Used for folder display paths
- Browse item display names (line 9702): `const displayName = i.display_name || formatEpisodeTitle(i.name, i.type);`

### To Fix Episode Ranges (e19 vs e19-20)
Need to modify the regex replacement to preserve episode ranges:
```javascript
// Instead of just extracting first episode, capture and preserve the range
// Change this pattern to handle: S01E19-20 → E19-20 or S01E19-E20 → E19-20
```

---

## 2. SHUFFLE MODE STATE MANAGEMENT

### State Variable: `/home/maxime/Streaming/src/index.html` Line 4901
```javascript
let onDemandPlayMode = "single";  // Can be: "single", "shuffle", or "chronological"
```

### Setting/Getting Play Mode
**Setter**: `setOnDemandPlayMode()` (line ~5245)
```javascript
function setOnDemandPlayMode(mode){
  const normalized = mode === "chronological" ? "chronological" : (mode === "shuffle" ? "shuffle" : "single");
  onDemandPlayMode = normalized;
  // Updates UI labels for shuffle indicator
}
```

### Storage & Persistence
**In-Memory Only**: Currently stored only as a JavaScript variable, NOT persisted to:
- localStorage
- sessionStorage
- Server-side session

### Navigation Stack
**Location**: `/home/maxime/Streaming/src/index.html` Lines 7577-7579
```javascript
if(currentFolderPlayPath && onDemandPlayMode && onDemandPlayMode !== "single"){
  pushNav({type:"folder_play", path:currentFolderPlayPath, playMode:onDemandPlayMode,
           folderLabel:currentFolderPlayPath.split("/").pop()});
}
```

### Back Button Handling
**Location**: `/home/maxime/Streaming/src/index.html` Lines 9117-9180
- When back is pressed from folder playback, `navigateBack()` restores `prev.playMode`
- Play mode IS restored when navigating back to a folder (via `setOnDemandPlayMode(d.play_mode || prev.playMode)`)
- **Issue**: State NOT saved on regular browser back button or navigation to home

### Where Play Mode is Used
- **Line 6652**: Determines if progress should save to chronological checkpoint
- **Line 6710**: Affects queue preview in "All Seasons" view when shuffled
- **Line 7378**: Sent to `/api/play_folder` endpoint
- **Line 9154**: Sent in body when restoring folder playback
- **Line 9573-9611**: `startFolderPlayback()` sends play_mode to backend

### API Endpoint: `/api/play_folder`
**Location**: `/home/maxime/Streaming/src/start_server.py` Lines 3774-3863

```python
# Client sends: {"path": ..., "play_mode": "shuffle"|"chronological", "token": ...}
# Server reads: play_mode = str(body.get("play_mode") or "shuffle").strip().lower()
# Returned to client: "play_mode": play_mode (in JSON response)
```

### To Save Shuffle State on Back Button
1. Add localStorage persistence when mode changes
2. Load from localStorage in navigation restoration
3. Example key: `maxistreams.ondemand.playmode.${currentFolderPlayPath}`

---

## 3. BACK BUTTON NAVIGATION

### Implementation: `/home/maxime/Streaming/src/index.html` Lines 2779, 9117-9200

```html
<!-- Button Definition (line 2779) -->
<button id="contentBackBtn" style="display:none" title="Go back" onclick="navigateBack()">&#8592; Back</button>
```

### Navigation Stack Structure
```javascript
const navStack = [];  // Global stack of navigation history

// Push states:
pushNav({type: "home"});
pushNav({type: "channel", channelId: ..., channelLabel: ...});
pushNav({type: "browse", path: ..., section: ...});
pushNav({type: "folder_play", path: ..., playMode: ..., folderLabel: ...});
```

### pushNav() Function (Used to track navigation)
- Called when switching modes (setMode, line 8630-8650)
- Called when navigating to browse folders (loadFolder, line 9650)
- Called when switching between channels
- **navStackSuppressNext flag**: Prevents re-pushing when restoring state

### navigateBack() Logic (Lines 9117-9200)
1. **Pop from stack**: `const prev = navStack.pop();`
2. **Handle home**: Switch mode to "channels" if `prev.type === "home"`
3. **Handle channel**: 
   - Switch mode to "channels"
   - Find channel in `cachedChannels` (may retry up to 10x with 300ms delays)
   - Call `playChannel(ch, sidebarEl)`
4. **Handle folder_play**:
   - Switch mode to "browse"
   - Fetch `/api/play_folder` with original path and playMode
   - Restore media state (duration, episode, queue preview)
   - Call `loadFolder()` to populate sidebar

### updateContentBackBtn() (Line ~8820)
Shows/hides back button based on stack length:
```javascript
// If navStack.length > 0, show button; else hide it
```

### Key Issue: No State Persistence on Page Reload
- Stack is cleared on page refresh
- History depends on `window.history` or hash-based restoration
- Partial URL restoration via hash (line 9865)

---

## 4. CONTENT LOADING & DISPLAY

### Browse Mode Loading

**Main Function**: `loadFolder()` (Lines 9650-9812)
```javascript
function loadFolder(path, sidebarOnly = false){
  // 1. Push navigation history (if not sidebarOnly)
  // 2. Fetch /api/list?path=...
  // 3. Render items (folders and .mp4 files)
  // 4. Handle folder structure display
}
```

**API Endpoint**: `/api/list` (Python server line ~2224)
- Returns directory listing with folders and .mp4 files
- Server-side natural sorting

**Item Display** (line 9702):
```javascript
const displayName = i.display_name || formatEpisodeTitle(i.name, i.type);
const previewTitle = i.display_title || formatDisplayPath(i.path, i.type);
```

### Channels Mode Loading

**Main Function**: `loadChannels()` (Lines 8692-8820)
```javascript
function loadChannels(){
  // 1. Fetch channels.json
  // 2. Fetch /api/presence (viewer count)
  // 3. Render channel items and sub-channels
  // 4. Apply viewer badges
  // 5. Set up expand/collapse for sub-channels
}
```

**Channel Structure** (from channels.json):
```json
{
  "name": "Cartoons",
  "id": "cartoons",
  "folders": ["Show1", "Show2", ...],
  "subChannels": [
    {"name": "Adult Cartoons", "id": "adult-cartoons", "folders": [...]}
  ]
}
```

### On-Demand Playback Flow

**Play File** → Fetch `/api/play_file` or `/api/play_folder`
↓
**Server Response** contains:
- `playlist`: Path to m3u8 file
- `slot`: Stream identifier
- `display_title`: Formatted title
- `source_path`: File path
- `duration_seconds`: Video length
- `episode_index` / `episode_total`: Queue position
- `queue_preview`: Next episodes (for shuffle)
- `play_mode`: "single", "shuffle", or "chronological"

**Client Updates**:
1. `setOnDemandDuration()`
2. `setOnDemandPlayMode()`
3. `setOnDemandEpisodeState()`
4. `setOnDemandQueuePreview()`
5. Play video via HLS.js

### Virtual Channels (Random Selection)
**Location**: Line ~6165
- Channels can be marked `virtual: true`
- `playVirtualChannel()` shuffles files from multiple folders
- Example: "Random Adult" mixes all Adult Swim shows

---

## 5. COVER ART LOADING & DISPLAY

### API Endpoint: `/api/folder_cover`
**Location**: `/home/maxime/Streaming/src/start_server.py` Lines 2263-2314

```python
# Request: GET /api/folder_cover?path=<encoded_path>
# 
# For directories:
#   Search order: cover.jpg, cover.jpeg, cover.png, cover.webp,
#                 poster.jpg, poster.jpeg, poster.png, folder.jpg, folder.png
#
# For files:
#   1. Look for sidecar image with same stem (e.g., Show.mkv → Show.jpg)
#   2. Fallback: Check parent folder for cover.*
#
# Response: Image file with Cache-Control: "public, max-age=3600"
```

### Frontend Implementation: `/home/maxime/Streaming/src/index.html` Line 8789
```javascript
img.src = `/api/folder_cover?path=${encodeURIComponent(path)}`;
```

### Current Loading Strategy: **Top-to-Bottom (Already Optimal)**
1. Standard cover names checked first (cover.jpg, poster.jpg, etc.)
2. Each channel/folder makes ONE request to this endpoint
3. Response is cached for 1 hour (Cache-Control header)
4. Browser uses HTTP caching to avoid re-fetching

### Image Loading Context
- **Browse sidebar thumbnails**: Loaded when folder is displayed
- **Channel thumbnails** (from covers in channel folders): Lazy-loaded via img tags
- **Player background**: Loaded for currently playing show

### Potential Optimizations
1. **Batch loading**: Request multiple covers in single API call
2. **Progressive loading**: Load thumbnails as they enter viewport
3. **Cover metadata endpoint**: Cache available covers server-side
4. **Fallback colors**: Use dominant color if no cover found

---

## 6. CHANNEL CONFIGURATION STRUCTURE

**File**: `/home/maxime/Streaming/channels.json`

### Top-Level Channel Entry
```json
{
  "name": "Sitcoms",
  "id": "sitcoms",
  "folders": [
    "Better Off Ted",
    "Brooklyn Nine-Nine",
    "Community",
    "How I Met Your Mother",
    "Mac Miller Show",
    "Malcolm In The Middle",
    "Modern Family",
    "My Name Is Earl",
    "New Girl",
    "That 70s Show",
    "The Office",
    "Trailer Park Boys"
  ]
}
```

### With Sub-Channels
```json
{
  "name": "Cartoons",
  "id": "cartoons",
  "folders": [/* all shows */],
  "subChannels": [
    {
      "name": "Adult Cartoons",
      "id": "adult-cartoons",
      "folders": [/* filtered list */],
      "subChannels": [
        {"name": "Adult Swim", "id": "adult-swim-ch", "folders": [...]}
      ]
    }
  ]
}
```

### To Add Show to Sitcoms
**Current Entry** (Lines ~72-78):
```json
{
  "name": "Sitcoms",
  "id": "sitcoms",
  "folders": ["Better Off Ted", "Brooklyn Nine-Nine", ...],
  "subChannels": [...]
}
```

**Add Arrested Development**: Insert into `folders` array:
```json
"folders": [
  "Arrested Development",  // ← Add this
  "Better Off Ted",
  "Brooklyn Nine-Nine",
  ...
]
```

**Current Full Entry**: Around line 72-78 in channels.json

---

## 7. KEY IMPLEMENTATION DETAILS

### Session Management
- **User Authentication**: Via token (localStorage or sessionStorage)
- **Resume Points**: Stored server-side for chronological mode
- **Active Slots**: Tracked by FFmpeg streaming slot ID
- **Play State**: Stored in-memory per browser tab (not synced)

### File Organization
```
/home/maxime/Streaming/
├── src/
│   ├── start_server.py          # Main backend (3950 lines)
│   ├── index.html                # Frontend app (10075 lines)
│   ├── configurations/
│   │   ├── config.json          # Server config
│   │   ├── users.json           # Auth database
│   │   └── title_cleanup.json   # Episode name mappings
├── channels.json                 # Channel structure
├── on_demand/                    # FFmpeg streaming output
├── public/                       # Static assets
└── chat_history/                # Persistent chat logs
```

### State Layers
1. **Frontend JS Variables**: `onDemandPlayMode`, `currentChannelId`, `currentPath`
2. **Browser Storage**: localStorage (auth, theme), sessionStorage (UI state)
3. **Server Sessions**: User auth tokens in `/src/configurations/users.json`
4. **File System**: Cover images, episode cache, resume points, chat history

---

## 8. CHANGES NEEDED FOR REQUESTED FEATURES

### Fix Episode Titles (e19 vs e19-20)
**Files to modify**: 
- `/home/maxime/Streaming/src/index.html` Lines 7210-7227

**Changes**:
1. Update regex substitution to preserve episode ranges
2. Test with examples: "S01E19-20", "S01E19-E20", "1x19-20"

### Save Shuffle State on Back Button
**Files to modify**:
- `/home/maxime/Streaming/src/index.html` Line 5245 (setOnDemandPlayMode)
- `/home/maxime/Streaming/src/index.html` Line 9117 (navigateBack)

**Changes**:
1. Add `localStorage` save in `setOnDemandPlayMode()`
2. Add restore in `navigateBack()` for folder_play type
3. Key format: `maxistreams.ondemand.playmode.${folderPath}`

### Add Arrested Development to Sitcoms
**Files to modify**:
- `/home/maxime/Streaming/channels.json` Line ~72-78

**Changes**:
1. Add "Arrested Development" to Sitcoms folders array
2. Keep alphabetical order for consistency

### Optimize Cover Art (Top to Bottom)
**Currently**: Already implemented optimally
- Server checks standard names first
- Caches responses with 1-hour TTL
- No changes needed unless batch loading desired

### Create Music Videos Sub-Channel
**Files to modify**:
- `/home/maxime/Streaming/channels.json` (find "Music Videos" entry)

**Changes**:
1. Convert flat "Music Videos" to have subChannels
2. Example: Break by genre (Hip-Hop, Rock, Pop, etc.)
3. Update folders array to include all source folders

---

## 9. QUICK REFERENCE: KEY LINE NUMBERS

| Feature | File | Lines |
|---------|------|-------|
| formatEpisodeTitle | index.html | 7210-7227 |
| setOnDemandPlayMode | index.html | 5245-5250 |
| onDemandPlayMode var | index.html | 4901 |
| navigateBack | index.html | 9117-9200 |
| loadFolder | index.html | 9650-9812 |
| loadChannels | index.html | 8692-8820 |
| /api/folder_cover | start_server.py | 2263-2314 |
| /api/play_folder | start_server.py | 3774-3863 |
| /api/list | start_server.py | ~2200-2250 |
| channels.json | channels.json | 1-150+ |
| Sitcoms channel | channels.json | ~72-78 |
| Music Videos | channels.json | ~150+ |

---

## 10. DEPENDENCIES & TOOLS

### Backend
- Python 3.x with standard library (http.server, threading, json)
- FFmpeg (for streaming/encoding)
- Natural sort implementation (for file ordering)

### Frontend
- Vanilla JavaScript (ES6+)
- HLS.js (for video playback)
- No external frameworks required

### Configuration
- JSON format for channels, config, users
- Atomic file writes for data persistence

---

## Summary

MaxiStreams is a well-structured streaming app with clear separation of concerns:
- **Backend**: Handles media discovery, playback scheduling, and cover art serving
- **Frontend**: Manages UI state, navigation, and playback control
- **Config**: JSON-driven channel structure for easy customization

All requested features have clear implementation paths without major refactoring needed.
