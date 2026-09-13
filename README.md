# Southwest Water Ledger

A single-page site tracking water use and rainfall trends across the Southwestern United States (Arizona, California, Nevada, New Mexico, Utah, Colorado):

- Freshwater withdrawals by state and sector
- A ten-year rainfall outlook by city
- A drag-the-decade map comparing rainfall from the 1950s forward

Water-use and decade-by-decade rainfall figures are illustrative estimates, not a live data feed — see the Methodology section on the page for details.

## Running locally

This is a static, dependency-free HTML file. Open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
