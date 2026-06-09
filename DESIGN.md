# Photo Globe — Design Document

An interactive 3D globe photo gallery for a travel photographer. Users spin and zoom a globe; clicking a location reveals photos taken there.

---

## Concept

- Google Earth-style 3D globe as the primary UI
- Every visited location is a clickable marker
- Clicking a marker opens a photo lightbox for that location
- Public portfolio — polished, fast-loading

---

## Stack

| Layer | Technology | Reason |
|---|---|---|
| Backend | Python + FastAPI | Great for image processing, EXIF reading, serving files |
| Database | SQLite | No server process, easy backup, sufficient for 5,000+ photos |
| Frontend | React + CesiumJS | True 3D globe feel, smooth zoom/pan/spin, polished look |
| Image processing | Pillow | EXIF extraction, multi-size thumbnail generation |

---

## Project Components

### 1. Ingest Script
- Walks photo folders recursively
- Reads EXIF data: GPS coordinates, date taken
- Populates SQLite database
- Flags photos without GPS for manual tagging

### 2. Thumbnail Generator
- Generates 3 sizes per photo:
  - **Small (200px)** — used for globe marker previews
  - **Medium (800px)** — used in lightbox viewer
  - **Original** — served on demand

### 3. FastAPI Backend
- REST API: photo list, search, metadata lookup
- Serves image files (thumbnails + originals)
- Endpoints for the admin tagger (read/write locations)

### 4. Globe UI (CesiumJS)
- 3D Earth with smooth zoom and spin
- Photo markers positioned at GPS coordinates
- Marker clustering for dense areas (e.g. cities with many photos)
- Click marker → open photo viewer

### 5. Photo Viewer (Lightbox)
- Opens on marker click
- Shows medium-res photo with metadata (date, location name)
- Navigate between photos at the same location
- Link to full-res original

### 6. Admin Tagger
- Lists all photos without GPS coordinates
- Two tagging methods (TBD):
  - Click on a map to assign lat/lng
  - Type a place name (geocoded to coordinates)
- Saves location back to SQLite

---

## Database Schema (draft)

```sql
CREATE TABLE photos (
  id          INTEGER PRIMARY KEY,
  filename    TEXT NOT NULL,
  filepath    TEXT NOT NULL,
  lat         REAL,
  lng         REAL,
  date_taken  TEXT,
  location_name TEXT,
  trip        TEXT,
  description TEXT,
  tagged      INTEGER DEFAULT 0  -- 0 = needs tagging, 1 = done
);
```

---

## Project Structure

```
photo-globe/
├── backend/
│   ├── main.py          # FastAPI app
│   ├── database.py      # SQLite connection + queries
│   ├── models.py        # Pydantic models
│   └── routes/
│       ├── photos.py
│       └── admin.py
├── frontend/
│   └── src/
│       ├── Globe.tsx        # CesiumJS globe component
│       ├── PhotoViewer.tsx  # Lightbox
│       ├── AdminTagger.tsx  # Location tagging UI
│       └── App.tsx
├── scripts/
│   ├── ingest.py        # EXIF extraction → SQLite
│   └── thumbnails.py    # Generate thumbnail sizes
├── photos/              # Original photos (symlinked or copied)
├── thumbnails/          # Generated thumbnails
└── data.db              # SQLite database
```

---

## Open Questions

1. **Photo storage:** Keep originals in place (symlink) or copy into project? Copying is safer; symlinking saves disk space.
2. **Trip/album grouping:** Group photos by trip (e.g. "Japan 2024") or flat timeline + location only?
3. **Manual tagger UX:** Click-on-map or type-a-city-name for assigning locations to untagged photos?

---

## Scale Considerations

- **5,000+ photos** expected
- Thumbnail generation is a one-time (and incremental) batch job
- Globe uses marker clustering to avoid visual overload in dense areas
- SQLite with indexes on `lat`, `lng`, `date_taken` handles read-heavy portfolio load easily
- Lazy-load full-res originals only on demand

---

*Created: 2026-06-09*
