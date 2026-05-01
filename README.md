# xdash

Each widget/page is in its own folder. Drop the folder into your Collibra environment — no separate authentication is needed, as the Collibra server handles it.

---

## Community Explorer (`communityExplorer-offline.html`)

A self-contained HTML dashboard for browsing Collibra communities and visualizing asset distribution by status using interactive bar and pie charts.

### Features

- Hierarchical community tree with search/filter
- Asset count badges per community
- Animated bar and pie charts (canvas-based, no external dependencies)
- Hover tooltips and chart type toggle
- Direct links into the Collibra UI

### Deployment

This file must be deployed to the Collibra `/dgc/images` directory using the **Collibra Console backup/restore** method.

#### Steps

1. **Package the file** — Place `communityExplorer-offline.html` inside a backup archive that mirrors the Collibra images directory structure:
   ```
   dgc/images/xdash/communityExplorer-offline.html
   ```

2. **Open Collibra Console** — Navigate to your Collibra Console (typically `https://<host>/console`).

3. **Go to Backup & Restore** — Under the *DGC* node, select **Backup & Restore**.

4. **Restore** — Upload the backup archive. Collibra will extract and place files into the correct locations under `/dgc/images`.

5. **Verify** — After restore, the file should be accessible at:
   ```
   https://<host>/dgc/images/xdash/communityExplorer-offline.html
   ```

### Notes

- The page calls the Collibra REST API (`/rest/2.0`) using `credentials: 'include'`, so users must be logged into Collibra in the same browser session.
- No external libraries or CDN dependencies — the file works entirely offline once served.
