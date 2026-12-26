# New API Endpoints - Quick Reference

## Watch Time Tracking

### Add Watch Time
```
POST /api/watch_time/add?seconds=600&token=USER_TOKEN
```
**Parameters:**
- `seconds` (required): Number of seconds watched
- `token` (required): Authentication token

**Response:**
```json
{
  "global": 123456,
  "user": 5400
}
```

### Get Watch Time Leaderboard
```
GET /api/watch_time/leaderboard
```
**Response:**
```json
{
  "leaderboard": [
    {"username": "Fenix", "watch_time_seconds": 1234567},
    {"username": "flubstub420", "watch_time_seconds": 987654},
    ...
  ]
}
```

---

## Patch Notes

### Get Latest Patch Notes
```
GET /api/patch_notes/latest
```
**Response:**
```json
{
  "latest": {
    "version": "2.2.0",
    "date": "2026-12-26",
    "title": "Latest Release",
    "content": "Release notes here",
    "changes": []
  }
}
```

### Get All Patch Notes
```
GET /api/patch_notes/all
```
**Response:**
```json
{
  "notes": [
    {"version": "2.2.0", "date": "2026-12-26", ...},
    {"version": "2.1.0", "date": "2026-12-20", ...},
    ...
  ]
}
```

---

## Email Preferences

### Set Email Subscription
```
POST /api/email_preference
Content-Type: application/json

{
  "token": "USER_TOKEN",
  "opt_in": true
}
```

**Response:**
```json
{
  "ok": true,
  "subscribed": true
}
```

---

## Implementation Examples

### Track User Watch Time (from frontend)
```javascript
// When user stops watching or at regular intervals
fetch('/api/watch_time/add?seconds=600&token=' + authToken)
  .then(r => r.json())
  .then(d => {
    console.log('User total watch time:', d.user, 'seconds');
    console.log('Global watch time:', d.global, 'seconds');
  });
```

### Display Leaderboard
```javascript
fetch('/api/watch_time/leaderboard')
  .then(r => r.json())
  .then(d => {
    d.leaderboard.forEach((user, idx) => {
      const hours = (user.watch_time_seconds / 3600).toFixed(1);
      console.log(`${idx + 1}. ${user.username}: ${hours} hours`);
    });
  });
```

### Subscribe to Patch Notes
```javascript
fetch('/api/email_preference', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    token: authToken,
    opt_in: true
  })
})
  .then(r => r.json())
  .then(d => console.log('Subscription updated:', d.subscribed));
```

---

## Data Storage

### Watch Time File
Location: `output/watch_time.json`

```json
{
  "global_watch_time_seconds": 1234567,
  "per_user_watch_time": {
    "Fenix": 1234567,
    "flubstub420": 987654
  }
}
```

### Patch Notes Config
Location: `src/configurations/patch-notes-config.json`

```json
{
  "patch_notes": [
    {
      "version": "1.0.0",
      "date": "2026-12-26",
      "title": "Initial Release",
      "content": "First release of MaxiStreams",
      "changes": []
    }
  ],
  "subscribers": [],
  "settings": {
    "enabled": true,
    "auto_send": false
  }
}
```

---

## Admin Operations

### Add Patch Notes
Manually edit `src/configurations/patch-notes-config.json`:
```json
{
  "patch_notes": [
    {
      "version": "2.3.0",
      "date": "2026-12-27",
      "title": "New Features & Fixes",
      "content": "Full changelog here",
      "changes": ["Added X", "Fixed Y", "Improved Z"]
    }
  ]
}
```

Then server will serve via `/api/patch_notes/latest` and `/api/patch_notes/all`.

---

## Notes

- All times are in UTC
- Watch time tracked per authenticated user only
- Email subscription is stored per user in auth database
- Patch notes are read from JSON file each time (no caching)
- Leaderboard returns top 5 entries by default
