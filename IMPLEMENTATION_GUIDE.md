# MaxiStreams - Implementation Guide

This guide provides step-by-step instructions for implementing the requested features.

---

## Feature 1: Fix Episode Titles (e19 vs e19-20)

### Problem
- Input: `S01E19-20` or `S01E19-E20`
- Current output: `E19` (loses the range)
- Expected output: `E19-20`

### Location
**File**: `/home/maxime/Streaming/src/index.html`  
**Lines**: 7210-7227

### Current Code
```javascript
function formatEpisodeTitle(name, type="file"){
  // ... normalization code ...
  
  cleaned = cleaned.replace(
    /^(?:S\d{1,2}E(\d{1,2})(?:\s*[-–]\s*E?\d{1,2})?|(\d{1,2})x(\d{1,2})(?:\s*[-–]\s*\d{1,2})?)\b/i,
    (_, epFromSeason, _seasonNum, epFromX) => `E${(epFromSeason || epFromX || "").replace(/^E/i, "")}`
  );
  // ... trim and return ...
}
```

### Why It's Broken
The regex captures ONLY the first episode number via groups `epFromSeason` or `epFromX`. The range part `(?:\s*[-–]\s*E?\d{1,2})?` is non-capturing, so it's matched but not extracted.

### Solution
Replace the substitution function to handle the range:

```javascript
cleaned = cleaned.replace(
  /^S\d{1,2}E(\d{1,2})(?:\s*[-–]\s*E?(\d{1,2}))?/i,
  (match, ep1, ep2) => ep2 ? `E${ep1}-${ep2}` : `E${ep1}`
).replace(
  /^(\d{1,2})x(\d{1,2})(?:\s*[-–]\s*(\d{1,2}))?/i,
  (match, _, ep1, ep2) => ep2 ? `E${ep1}-${ep2}` : `E${ep1}`
);
```

### Test Cases
```
Input                    → Expected Output
"S01E19-20 Title"        → "E19-20 Title"
"S01E19-E20 Title"       → "E19-20 Title"
"1x19-20 Title"          → "E19-20 Title"
"S01E19 Title"           → "E19 Title"
"1x19 Title"             → "E19 Title"
```

---

## Feature 2: Save Shuffle State on Back Button

### Problem
- User selects shuffle mode for a TV show folder
- User navigates to home
- User clicks back
- Expected: Returns to show in shuffle mode
- Actual: May return to shuffle mode or single mode (not persistent)

### Locations
**File 1**: `/home/maxime/Streaming/src/index.html` Lines 5245-5250  
**File 2**: `/home/maxime/Streaming/src/index.html` Lines 9117-9200  
**File 3**: `/home/maxime/Streaming/src/index.html` Line 9150-9170

### Implementation Steps

#### Step 1: Add Persistence in setOnDemandPlayMode()
**Location**: Line ~5245

**Before:**
```javascript
function setOnDemandPlayMode(mode){
  const normalized = mode === "chronological" ? "chronological" : (mode === "shuffle" ? "shuffle" : "single");
  onDemandPlayMode = normalized;
  // ... UI updates ...
}
```

**After:**
```javascript
function setOnDemandPlayMode(mode){
  const normalized = mode === "chronological" ? "chronological" : (mode === "shuffle" ? "shuffle" : "single");
  onDemandPlayMode = normalized;
  
  // Persist to localStorage with current folder path
  if(currentFolderPlayPath){
    try {
      const storageKey = `maxistreams.ondemand.playmode.${currentFolderPlayPath}`;
      localStorage.setItem(storageKey, normalized);
    } catch(_){}
  }
  
  // ... UI updates ...
}
```

#### Step 2: Add Restore in navigateBack()
**Location**: Line ~9150-9170 (in the folder_play handling)

**Before:**
```javascript
} else if(prev.type === "folder_play"){
  if(mode !== "browse"){ navStackSuppressNext = true; setMode("browse"); }
  // ... fetch and restore ...
  .then(d => {
    if(reqToken !== playRequestToken) return;
    activeSlot = d.slot;
    setOnDemandDuration(d.duration_seconds);
    setOnDemandPlayMode(d.play_mode || prev.playMode);  // ← Uses server's play_mode
```

**After:**
```javascript
} else if(prev.type === "folder_play"){
  if(mode !== "browse"){ navStackSuppressNext = true; setMode("browse"); }
  
  // Try to restore saved play mode from localStorage
  let savedPlayMode = "shuffle";  // default
  if(prev.path){
    try {
      const storageKey = `maxistreams.ondemand.playmode.${prev.path}`;
      const stored = localStorage.getItem(storageKey);
      if(stored === "shuffle" || stored === "chronological" || stored === "single"){
        savedPlayMode = stored;
      }
    } catch(_){}
  }
  
  // ... fetch and restore ...
  .then(d => {
    if(reqToken !== playRequestToken) return;
    activeSlot = d.slot;
    setOnDemandDuration(d.duration_seconds);
    setOnDemandPlayMode(d.play_mode || savedPlayMode || prev.playMode || "shuffle");
```

### Key Considerations
1. **Storage Key Format**: `maxistreams.ondemand.playmode.${folderPath}` (uses full path as key)
2. **Fallback Chain**: Server's response → localStorage → prev.playMode → default "shuffle"
3. **Error Handling**: Wrapped in try/catch to handle localStorage quota exceeded
4. **Persistence Timing**: Mode saved EVERY time user changes it, not just on navigation

---

## Feature 3: Add Arrested Development to Sitcoms

### Location
**File**: `/home/maxime/Streaming/channels.json`  
**Lines**: ~72-78

### Current Entry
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

### Updated Entry
```json
{
  "name": "Sitcoms",
  "id": "sitcoms",
  "folders": [
    "Arrested Development",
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

### Requirements
1. Folder named "Arrested Development" must exist in media root
2. Contains episode files (MP4/MKV format)
3. Optional: Include cover art as `Arrested Development/cover.jpg` or `Arrested Development/poster.jpg`

### After Change
- Channel loads immediately (no server restart needed)
- Episodes play in shuffle or chronological mode
- Browse mode displays show in Sitcoms section

---

## Feature 4: Optimize Cover Art Loading (Top to Bottom)

### Status: ✅ ALREADY IMPLEMENTED

The cover art loading is already optimized to load top-to-bottom. No changes needed.

### Current Implementation
**Location**: `/home/maxime/Streaming/src/start_server.py` Lines 2263-2314

**Search order**:
1. `cover.jpg`, `cover.jpeg`, `cover.png`, `cover.webp`
2. `poster.jpg`, `poster.jpeg`, `poster.png`
3. `folder.jpg`, `folder.png`

**Caching**: HTTP Cache-Control header set to `public, max-age=3600` (1 hour)

### Performance Profile
- One request per unique folder path
- Browser caches response for 1 hour
- If file not found, returns 404 (not cached)
- Thumbnail displays immediately from browser cache on subsequent loads

### Optional Enhancement: Batch Cover Loading
If you want to load multiple covers in one request:

```python
# New endpoint: /api/folder_covers
# Request: POST with array of paths
# Response: { "paths": { "/path1": "data:image/...", "/path2": "..." } }
```

---

## Feature 5: Create Music Videos Sub-Channel

### Location
**File**: `/home/maxime/Streaming/channels.json`  
**Lines**: Search for "Music Videos"

### Current Entry
```json
{
  "name": "Music Videos",
  "id": "music-videos",
  "folders": ["Music-Videos"]
}
```

### Option A: By Genre
**Updated Entry**:
```json
{
  "name": "Music Videos",
  "id": "music-videos",
  "folders": ["Music-Videos"],
  "subChannels": [
    {
      "name": "Hip-Hop",
      "id": "music-videos-hiphop",
      "folders": ["Music-Videos/Hip-Hop"]
    },
    {
      "name": "Rock",
      "id": "music-videos-rock",
      "folders": ["Music-Videos/Rock"]
    },
    {
      "name": "Pop",
      "id": "music-videos-pop",
      "folders": ["Music-Videos/Pop"]
    },
    {
      "name": "Electronic",
      "id": "music-videos-electronic",
      "folders": ["Music-Videos/Electronic"]
    }
  ]
}
```

### Option B: By Artist/Channel
**Updated Entry**:
```json
{
  "name": "Music Videos",
  "id": "music-videos",
  "folders": ["Music-Videos"],
  "subChannels": [
    {
      "name": "Official Videos",
      "id": "music-videos-official",
      "folders": ["Music-Videos/Official"]
    },
    {
      "name": "Live Performances",
      "id": "music-videos-live",
      "folders": ["Music-Videos/Live"]
    },
    {
      "name": "Covers & Mashups",
      "id": "music-videos-covers",
      "folders": ["Music-Videos/Covers"]
    }
  ]
}
```

### Implementation Steps
1. Organize physical folder structure:
   ```
   Music-Videos/
   ├── Hip-Hop/
   │   └── [video files]
   ├── Rock/
   │   └── [video files]
   └── ...
   ```

2. Add subChannels array to channels.json entry

3. Create cover images for each genre folder (optional):
   ```
   Music-Videos/Hip-Hop/cover.jpg
   Music-Videos/Rock/cover.jpg
   ```

### After Implementation
- Main "Music Videos" channel shows all videos
- Sub-channels filter by selected category
- Browse mode displays full folder tree
- Each sub-channel can be favorited independently

---

## Development Workflow

### Testing Changes

#### Test formatEpisodeTitle
```javascript
// In browser console while on page:
console.log(formatEpisodeTitle("S01E19-20 Episode Title.mp4", "file"));
console.log(formatEpisodeTitle("1x19-20 Episode Title.mp4", "file"));
console.log(formatEpisodeTitle("S01E19-E20 Episode Title.mp4", "file"));
```

#### Test Shuffle Mode Persistence
1. Open a folder (TV show)
2. Click "Shuffle" button
3. Navigate to home
4. Click back button
5. Verify shuffle mode is active (check localStorage):
   ```javascript
   localStorage.getItem("maxistreams.ondemand.playmode.{path}")
   ```

#### Test Channel Changes
1. Edit channels.json
2. Refresh browser (Ctrl+F5 for hard refresh)
3. New channel should appear immediately

### Deployment Notes
- **No server restart needed** for channels.json changes (loaded at runtime)
- **Browser cache**: Hard refresh (Ctrl+Shift+R) if changes don't appear
- **localStorage**: Each browser/domain has separate storage
- **Cover images**: Place in folder or as sidecar files, then refresh

---

## Debugging Checklist

### Episode Titles Not Formatting
- [ ] Check regex in formatEpisodeTitle() captures ranges
- [ ] Verify input filename contains episode pattern (S##E## or ##x##)
- [ ] Test regex in browser console
- [ ] Check if formatDisplayPath() is being used instead

### Shuffle Mode Not Persisting
- [ ] Verify setOnDemandPlayMode() is being called with correct mode
- [ ] Check localStorage has correct key format
- [ ] Verify localStorage is not disabled in browser
- [ ] Check navigateBack() reads from localStorage
- [ ] Confirm currentFolderPlayPath is set when mode changes

### Shows Not Appearing in Channels
- [ ] Verify folder name exactly matches channels.json entry
- [ ] Check folder exists in media root directory
- [ ] Hard refresh browser (Ctrl+Shift+R)
- [ ] Check browser console for errors
- [ ] Verify channels.json has valid JSON syntax

### Cover Images Not Loading
- [ ] Place image file in folder: `folder_name/cover.jpg`
- [ ] Verify image dimensions (aim for square, 500x500+)
- [ ] Try different formats: jpg, png, webp
- [ ] Clear browser cache and reload
- [ ] Check /api/folder_cover endpoint returns image

### Sub-Channels Not Working
- [ ] Verify JSON syntax is valid (use jsonlint.com)
- [ ] Check folder paths are correct
- [ ] Verify subChannels array is properly nested
- [ ] Ensure each sub-channel has unique `id`
- [ ] Hard refresh browser

---

## File Structure Reference

```
Current State:
index.html (10,075 lines)
  - Frontend app logic
  - All UI rendering
  - State management
  
start_server.py (3,950 lines)
  - Backend HTTP server
  - Media discovery
  - Stream management
  - API endpoints

channels.json
  - Channel definitions
  - Folder mappings
  - Sub-channel structure
```

---

## Expected Outcomes

After implementation:

✅ **Feature 1 (Episode Titles)**
- S01E19-20 → E19-20 displayed in browse
- 1x19-20 → E19-20 displayed in browse
- Single episodes still work: E19 → E19

✅ **Feature 2 (Shuffle Persistence)**
- Select shuffle for a show
- Navigate away and back
- Shuffle mode is remembered

✅ **Feature 3 (Arrested Development)**
- Appears in Sitcoms channel
- Episodes play normally
- Browse shows episodes

✅ **Feature 4 (Cover Optimization)**
- No action needed (already implemented)

✅ **Feature 5 (Music Videos Sub-Channel)**
- Main Music Videos channel shows all
- Sub-channels filter by category
- Each can be used independently
