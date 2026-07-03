# Ghostboard — Job Hunt Dashboard

A minimalist, real-time dashboard for tracking your job search journey. Displays statistics pulled from a Google Sheet with a stylish, animated interface.

## What is Ghostboard?

**Ghostboard** is a single-page HTML dashboard that visualizes your job application metrics:

- **Applied**: Total number of applications submitted
- **Ghosted**: Number of applications with no response (radio silence)
- **Rejected**: Number of explicit rejections received
- **Ghost Rate**: Percentage of applications that were ghosted
- **Still Waiting**: Applications pending a response

The dashboard automatically refreshes every 10 minutes and pulls data from a shared Google Sheet, making it easy to track your job hunt progress at a glance.

## Features

✨ **Live data updates** — Refreshes every 10 minutes from Google Sheets  
🎨 **Dark mode UI** — Clean, modern GitHub-inspired dark theme  
⚡ **Smooth animations** — Number counters animate when updating  
👻 **Floating ghost animation** — The emoji mascot floats gently  
📱 **Responsive design** — Works on desktop and mobile  
🔗 **No backend required** — Fully client-side, uses JSONP to bypass CORS  
📂 **Portable** — Works as a local file, on localhost, or deployed online  

## How to Set Up

### 1. Create Your Google Sheet

- Create a new Google Sheet (or use an existing one)
- Add these rows somewhere in the sheet:
  - `Applied` | (count)
  - `Ghosted` | (count)
  - `Rejected` | (count)
  - `In Progress` | (count) [optional — if omitted, it's calculated as Applied - Ghosted - Rejected]

Example layout (using rows 7–10, columns A–B):
```
Applied           45
Ghosted           12
Rejected          8
In Progress       25
```

### 2. Share the Google Sheet

- Click **Share** in the top-right corner
- Set **General access** to **"Anyone with the link"** (Viewer role minimum)
- Copy the share link — you'll extract the Sheet ID from it

### 3. Update the Configuration

Open `index.html` and find the configuration section at the top of the `<script>` block:

```javascript
const SHEET_ID = "1cA7CL5UyMC4s_CGF_o-0XoulG-fMm50OHoR_GFCs8xQ";  // your sheet ID
const SHEET_GID = "575119873";    // the tab's GID (from the URL: ?gid=...)
const RANGE     = "A7:B10";       // where your data lives
```

**How to find these values:**

- **SHEET_ID**: From your share link → `https://docs.google.com/spreadsheets/d/{SHEET_ID}/edit`
- **SHEET_GID**: Open the sheet, click on the tab (sheet name) you're using. The URL will have `#gid={GID}` or in the full URL: `?gid={GID}`
  - If the tab is the first/default tab, the GID is often `0`
  - Right-click the tab and select "Get link to this sheet" to see the exact GID
- **RANGE**: The cell range containing your labels and values (e.g., `A7:B10` for rows 7–10, columns A–B)

### 4. Open the Dashboard

**Option A: Local file**
- Save `index.html` to your computer
- Double-click it to open in your browser
- (JSONP allows this to work without CORS issues)

**Option B: Deploy online**
- Upload `index.html` to a web server, GitHub Pages, Netlify, Vercel, etc.
- Visit the URL in your browser

**Option C: Local server**
```bash
# Python 3
python -m http.server 8000

# Node.js (using http-server)
npx http-server
```

Then visit `http://localhost:8000`

## Usage

Once configured, the dashboard:
- Loads your job hunt stats immediately
- Displays them in an animated, visually appealing layout
- Refreshes automatically every 10 minutes
- Shows a status message with the last update time
- Reports any errors (e.g., sheet not shared properly)

### Updating Your Data

Simply edit the counts in your Google Sheet. The dashboard will pick up changes on the next refresh cycle (within 10 minutes).

## Customization

### Change Refresh Interval

In `index.html`, modify:
```javascript
const REFRESH_MINUTES = 10;  // change to desired interval
```

### Adjust Colors

Modify the CSS custom properties in the `<style>` block:
```css
:root {
  --bg: #0d1117;          /* background */
  --card: #161b22;        /* card background */
  --border: #2d333b;      /* borders */
  --text: #e6edf3;        /* text color */
  --muted: #8b949e;       /* muted/secondary text */
  --applied: #58a6ff;     /* applied card color */
  --ghosted: #b48ef0;     /* ghosted card color */
  --rejected: #f85149;    /* rejected card color */
  --ok: #3fb950;          /* success/okay color (not currently used) */
}
```

### Adjust Grid Layout

Modify the `.cards` grid CSS to change how cards are arranged:
```css
.cards {
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  /* Change minmax(220px, 1fr) to adjust card size and breakpoints */
}
```

## Troubleshooting

### "Couldn't load the sheet" error

**Issue**: "no response — is the sheet shared as \"Anyone with the link\"?"

**Solution**:
1. Verify the sheet is shared with **"Anyone with the link"** access
2. Double-check the `SHEET_ID` and `SHEET_GID` values
3. Ensure the `RANGE` (e.g., `A7:B10`) actually contains your data
4. Wait a moment and try again — Google's API can be slow

### Numbers show "–" (dash)

**Issue**: The dashboard loaded but shows dashes instead of numbers

**Solution**:
1. Check that your Google Sheet has rows labeled:
   - `Applied` (case-insensitive)
   - `Ghosted` (case-insensitive)
   - `Rejected` (case-insensitive)
2. Verify the `RANGE` includes all these rows
3. Ensure the count column (column B) contains numbers, not text

### Network error

**Issue**: "network error reaching Google"

**Solution**:
1. Check your internet connection
2. Verify Google Sheets isn't blocked by your firewall
3. Try again — may be a temporary Google API outage

## Project Structure

```
ghostboard/
├── README.md         ← You are here
└── index.html        ← The entire app (HTML + CSS + JavaScript in one file)
```

That's it! Single self-contained file, no build process, no dependencies.

## How It Works

1. **JSONP request** — The page uses `<script>` tags to fetch data from Google Sheets' visualization API, bypassing CORS restrictions
2. **Data parsing** — Extracts label/count pairs from the spreadsheet
3. **Animation** — Smoothly animates the number counters when data updates
4. **Auto-refresh** — Polls the sheet every 10 minutes (configurable)

## Notes

- The page works **offline-ish** — your last loaded data stays visible until the next refresh
- Changes to the Google Sheet take effect within the refresh interval (default 10 min)
- The sheet must stay shared; if you unshare it, the dashboard will show an error
- No data is stored or sent anywhere except to/from Google

## License

Use freely. Customize however you'd like.

---

Good luck with your job search! May your ghost rate be low. 👻
