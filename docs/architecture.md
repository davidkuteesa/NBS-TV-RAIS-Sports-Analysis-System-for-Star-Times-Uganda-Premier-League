# System Architecture
RAIS follows a modular three-tier web architecture optimized for live television studios:
1. **Producer/Coach Backend:** Authenticated portal for uploading fixtures, formations, video clips, and sponsor graphics.
2. **Data & API Layer:** PHP/PDO layer serving sanitized JSON payloads for match summaries, H2H stats, and league tables.
3. **Studio Presentation Interface:** High-contrast browser UI driven by AJAX and Highcharts for smooth on-air transitions.
