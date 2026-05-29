# SABnzbd + Sonarr/Radarr Kids Categories Setup

Yes: this can be done fully in the normal web UIs (no agentic session needed).

## Goal

Keep kids content separate by adding:

- `tv_kids`
- `movies_kids`

while keeping existing:

- `tv`
- `movies`

---

## 1) Create new categories in SABnzbd (Web UI)

1. Open SABnzbd: `http://<arr-lxc-ip>:8080`
2. Go to **Config → Categories**
3. Add categories:
   - Category: `tv_kids`
   - Folder/Path: `tv_kids` (or full path, see below)
   - Priority/PP: keep same as your current `tv` category
4. Add second category:
   - Category: `movies_kids`
   - Folder/Path: `movies_kids`
5. Save and reload SABnzbd.

### Example complete paths (optional but recommended)

- `/mnt/downloads/usenet/complete/tv_kids`
- `/mnt/downloads/usenet/complete/movies_kids`

If SAB uses relative category folders, ensure they resolve under your `complete` directory.

---

## 2) Configure Sonarr and Radarr to use new categories

### Sonarr (kids series)

1. **Settings → Download Clients → SABnzbd**
2. Either:
   - change existing Sonarr client category to `tv_kids`, or
   - add a second SAB client profile for kids with category `tv_kids`
3. Keep **Completed Download Handling = On**
4. Test connection.

### Radarr (kids movies)

1. **Settings → Download Clients → SABnzbd**
2. Set (or add separate client with) category `movies_kids`
3. Keep **Completed Download Handling = On**
4. Test connection.

> Practical approach: keep your normal Sonarr/Radarr instance for adult content (`tv`/`movies`) and use separate instances or dedicated download-client entries for kids categories so categories never mix.

---

## 3) Set separate download paths (optional)

Use distinct completed folders in SAB:

```text
/mnt/downloads/usenet/complete/tv
/mnt/downloads/usenet/complete/movies
/mnt/downloads/usenet/complete/tv_kids
/mnt/downloads/usenet/complete/movies_kids
```

SAB downloads/unpacks there first; Sonarr/Radarr then import into media libraries.

---

## 4) Optional separate Root Folders in Sonarr/Radarr

Create dedicated library roots:

- Sonarr kids root: `/mnt/media/tv_kids`
- Radarr kids root: `/mnt/media/movies_kids`

In Sonarr/Radarr:

1. **Settings → Media Management → Root Folders**
2. Add the kids root path
3. Assign kids shows/movies to these roots.

---

## 5) Folder structure + permissions best practices

### Recommended structure

```text
/mnt/downloads/usenet/complete/tv_kids
/mnt/downloads/usenet/complete/movies_kids
/mnt/media/tv_kids/<Show Name>/Season 01/*.mkv
/mnt/media/movies_kids/<Movie Name (Year)>/*.mkv
```

### Permissions

- Use one shared media group across apps (for example `media`, same GID in each LXC)
- Add service users (`sabnzbd`, `sonarr`, `radarr`, `jellyfin`) to that group
- Set directory group ownership to `media`
- Use group read/write and setgid on media trees so new files inherit group.

Example (run in the LXC where storage is mounted):

```bash
sudo chgrp -R media /mnt/downloads/usenet /mnt/media
sudo chmod -R 2775 /mnt/downloads/usenet /mnt/media
```

If you use unprivileged LXCs, make sure host/container UID/GID mappings match your media group strategy.

---

## Suggested operating model

- SAB categories control **download staging**
- Sonarr/Radarr root folders control **final library destination**
- Jellyfin reads only final media roots (not SAB complete folder)
- Keep kids libraries separate in Jellyfin:
  - Shows Kids → `/mnt/media/tv_kids`
  - Movies Kids → `/mnt/media/movies_kids`
