# MaxiStreams Quick Reference

## Component Map

### Core Files
| File | Purpose | Lines | Key Variables |
|------|---------|-------|----------------|
| `src/index.html` | Frontend app | 10,075 | `onDemandPlayMode`, `mode`, `currentChannelId` |
| `src/start_server.py` | Backend server | 3,950 | `CHAT_MESSAGES`, `AUTH_DB`, `mediaRoots` |
| `channels.json` | Channel config | ~200 | `folders`, `subChannels`, `id`, `name` |

---

## State Variables

### Primary Frontend State
```javascript
let mode = "channels";                    // "channels" | "browse"
let onDemandPlayMode = "single";          // "single" | "shuffle" | "chronological"
let currentChannelId = null;              // Current channel being played
let currentFolderPlayPath = null;         // Current folder in browse mode
let currentOnDemandPath = "";             // Current media file path
let currentPath = mediaRoot;              // Current browse directory
let cachedChannels = [];                  // Loaded channels from channels.json
let navStack = [];                        // Navigation history
let authToken = "";                       // User auth token
```

### Persistent Storage Keys
```javascript
// localStorage keys (persist across sessions)
localStorage.setItem("maxistreams.auth.lastUsername", username);
localStorage.setItem("maxistreams.theme.user.{user}", themeName);
localStorage.setItem("maxistreams.theme.vars.user.{user}", JSON.stringify(vars));
localStorage.setItem("maxistreams.ondemand.playmode.{path}", playMode);  // After Feature 2

// sessionStorage keys (persist within session only)
sessionStorage.setItem("ui_mode", mode);
sessionStorage.setItem("maxistreams.auth.token", token);
sessionStorage.setItem("sidebar.{path}.collapsed", isCollapsed);
```

---

## API Endpoints

### Media Discovery
| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/api/list` | GET | List folder contents | `{entries: [{name, path, type, ...}]}` |
| `/api/channels` | GET | (via channels.json) | Channel array |
| `/api/presence` | GET | Viewer counts by channel | `{channel_id: viewer_count}` |

### Playback
| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/api/play_file` | POST | Play single file | `{playlist, slot, duration_seconds, ...}` |
| `/api/play_folder` | POST | Play folder (shuffle/chronological) | Same as above + `queue_preview` |
| `/api/next_ondemand` | POST | Next episode in playlist | Same as above |
| `/on_demand/{slot}/output.m3u8` | GET | HLS stream playlist | M3U8 format |

### Media Cover Art
| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/api/folder_cover` | GET | Get cover image for path | Image file (jpg/png) |

### User Features
| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/api/cookies` | GET | Cookie leaderboard | `{count, leaderboard, your_clicks}` |
| `/api/blunts` | GET | Blunt hit leaderboard | `{count, leaderboard, your_hits}` |
| `/api/suggestions/add` | POST | Add suggestion | `{suggestions: [...]}` |
| `/api/favorites` | GET/POST | Manage favorites | Favorite path list |

---

## Function Index

### Display & Formatting
| Function | Location | Purpose |
|----------|----------|---------|
| `formatEpisodeTitle()` | 7210 | Format "S01E19-20" to "E19-20" |
| `formatDisplayPath()` | 7251 | Format full path display |
| `prettify_media_name()` | py:1596 | Python version for display |
| `setSelectionPreview()` | 7262 | Update preview text |

### State Management
| Function | Location | Purpose |
|----------|----------|---------|
| `setMode()` | 8630 | Switch between "channels"/"browse" |
| `setOnDemandPlayMode()` | 5245 | Set shuffle/single/chronological |
| `setOnDemandDuration()` | ~5280 | Update duration display |
| `setOnDemandEpisodeState()` | ~5300 | Update episode counter |

### Navigation
| Function | Location | Purpose |
|----------|----------|---------|
| `pushNav()` | ~8580 | Push state to history stack |
| `navigateBack()` | 9117 | Pop and restore from stack |
| `updateContentBackBtn()` | ~8820 | Show/hide back button |

### Content Loading
| Function | Location | Purpose |
|----------|----------|---------|
| `loadChannels()` | 8692 | Fetch and render channels |
| `loadFolder()` | 9650 | Fetch and render folder contents |
| `loadFolderSubgrid()` | 9473 | Load sub-folder preview |
| `playChannel()` | ~4284 | Start playing channel |

### Playback Control
| Function | Location | Purpose |
|----------|----------|---------|
| `startFolderPlayback()` | 9573 | Initiate folder play |
| `goToNextOnDemandEpisode()` | ~7280 | Play next episode |
| `stopVideo()` | ~8720 | Stop current playback |

---

## Common Task Workflows

### "I want to add a new show to Sitcoms channel"
1. Add folder to media root: `/media/Sitcoms/My New Show/`
2. Add show name to channels.json `"folders"` array
3. Place cover.jpg in folder (optional)
4. Refresh browser

### "Episode ranges show wrong (e19 vs e19-20)"
1. Edit `formatEpisodeTitle()` at line 7210
2. Update regex substitution pattern
3. Test in console: `formatEpisodeTitle("S01E19-20 Title.mp4", "file")`
4. Hard refresh page (Ctrl+Shift+R)

### "Save shuffle preference when going back"
1. Add localStorage save in `setOnDemandPlayMode()` (line 5245)
2. Add localStorage restore in `navigateBack()` (line 9150)
3. Use key: `maxistreams.ondemand.playmode.${path}`
4. Test: Select shuffle, go home, go back, verify mode restored

### "Create subchannel for Music Videos"
1. Update channels.json "Music Videos" entry
2. Add `"subChannels"` array
3. Each subchannel has own `id`, `name`, `folders`
4. Refresh browser

### "Debug why a show doesn't appear"
1. Verify folder exists: `ls -la /media/Sitcoms/`
2. Verify channels.json has exact folder name
3. Hard refresh: Ctrl+Shift+R
4. Check browser console for errors
5. Test API: `fetch('/api/list?path=/media/Sitcoms').then(r => r.json()).then(console.log)`

---

## Browser Developer Tools Helpers

### View Loaded Channels
```javascript
// In browser console:
fetch('channels.json').then(r => r.json()).then(c => console.table(c))
```

### Check Current Play Mode
```javascript
console.log("Mode:", mode);
console.log("Play Mode:", onDemandPlayMode);
console.log("Current Path:", currentFolderPlayPath);
```

### View Navigation Stack
```javascript
console.log("Navigation Stack:", navStack);
console.log("Stack Length:", navStack.length);
```

### Check localStorage
```javascript
// All MaxiStreams data:
Object.keys(localStorage).filter(k => k.includes("maxistreams")).forEach(k => {
  console.log(k, "→", localStorage.getItem(k));
});
```

### Test Cover Image Loading
```javascript
// Check if image exists for path:
fetch('/api/folder_cover?path=/media/ShowName').then(r => {
  console.log("Status:", r.status);
  if(r.ok) console.log("Image found!");
  else console.log("Image not found");
});
```

---

## Configuration Files

### channels.json Structure
```json
[
  {
    "name": "Display Name",           // Shows in UI
    "id": "unique-id",                // For routing
    "folders": ["Folder1", "Folder2"], // Media folder names (must exist)
    "virtual": false,                  // Optional: randomize across folders
    "subChannels": [                  // Optional: nested channels
      {
        "name": "Sub Name",
        "id": "sub-id",
        "folders": ["Folder1"],
        "subChannels": [...]           // Can nest further
      }
    ]
  }
]
```

### config.json (Server Settings)
```json
{
  "media_roots": ["/path/to/media"],
  "port": 5000,
  "listen_host": "0.0.0.0"
}
```

### users.json (Authentication)
```json
{
  "users": {
    "username": {
      "password_hash": "...",
      "enabled": true,
      "is_admin": false,
      "theme_pref": {...}
    }
  },
  "sessions": {
    "token_string": {
      "user_key": "username",
      "created_ts": 1234567890,
      "last_seen_ts": 1234567890
    }
  }
}
```

---

## Common Error Patterns

### "Show doesn't appear in channel"
- ❌ Folder name typo in channels.json
- ❌ Folder doesn't exist in media root
- ❌ Browser cache (clear with Ctrl+Shift+R)
- ✅ Exact folder name match required

### "Episode range formatting wrong"
- ❌ formatEpisodeTitle() regex incomplete
- ❌ Function not being called
- ❌ Browser cache
- ✅ Verify regex captures and preserves range

### "Shuffle mode resets"
- ❌ Not persisted to localStorage
- ❌ localStorage quota exceeded
- ❌ Private browsing mode
- ✅ Add localStorage save/restore code

### "Cover image doesn't show"
- ❌ Image file not in folder
- ❌ Wrong filename (not `cover.jpg`, etc.)
- ❌ Image too small or wrong format
- ❌ Browser cache
- ✅ Place `cover.jpg` in folder and hard refresh

### "Chronological mode not working"
- ❌ Not logged in (required for resumption)
- ❌ Resume point not saved
- ❌ User not authenticated
- ✅ Login first, then select "Chronological"

---

## Performance Tips

### Cover Art Loading
- ✅ Cached 1 hour by server (Cache-Control: max-age=3600)
- ✅ Browser caches responses automatically
- ✅ Check standard names first (cover.jpg, poster.png, etc.)
- 🔄 To invalidate cache: `Ctrl+Shift+Delete` → Clear site data

### Large Library Performance
- ✅ Folder listing uses natural sort
- ✅ Items rendered incrementally
- 🔄 Pagination could reduce memory (future feature)

### Video Streaming
- ✅ Uses HLS (HTTP Live Streaming)
- ✅ Adaptive bitrate via FFmpeg
- ✅ Slots limit concurrent streams
- 🔄 Check /on_demand/ directory for active slots

---

## Testing Checklist

Before deployment, verify:

- [ ] Episode title formatting works for ranges
- [ ] Shuffle mode persists across navigation
- [ ] New channels appear after editing channels.json
- [ ] Cover images load for all channels
- [ ] Back button works correctly
- [ ] Sub-channels expand/collapse properly
- [ ] Video playback resumes from correct position
- [ ] No console errors in browser DevTools
- [ ] Hard refresh shows latest changes
- [ ] Mobile view still works (responsive design)

---

## Support & Debugging

### Enable Verbose Logging
```javascript
// In browser console:
window._debug = true;
// Then reload page and check console
```

### Check Server Logs
```bash
# If using start_server.sh:
tail -f output/server.log

# Or run directly to see output:
python3 src/start_server.py
```

### Force Complete Refresh
```bash
# Hard refresh (bypass cache):
# Windows/Linux: Ctrl+Shift+R
# Mac: Cmd+Shift+R

# Or clear all storage:
# Browser DevTools → Application → Clear site data
```

### Test API Directly
```bash
# List media:
curl 'http://localhost:5000/api/list?path=/media/Shows'

# Get cover:
curl 'http://localhost:5000/api/folder_cover?path=/media/Shows/MyShow'

# Check presence:
curl 'http://localhost:5000/api/presence'
```

---

## Version Info

- **Frontend**: Vanilla JavaScript (ES6+)
- **Backend**: Python 3
- **Config Format**: JSON
- **Video Format**: MP4, MKV (via FFmpeg)
- **Streaming**: HLS (HTTP Live Streaming)

---

## Related Files

- **Analysis Document**: `CODEBASE_ANALYSIS.md` (comprehensive breakdown)
- **Implementation Guide**: `IMPLEMENTATION_GUIDE.md` (step-by-step instructions)
- **This File**: `QUICK_REFERENCE.md` (lookup tables and common tasks)
