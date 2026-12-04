# MetalPulse — Bilingual Multi-Currency Metal Price Tracker

Track 15 precious and industrial metals in **English / 中文** across **USD, MYR, CNY, and SGD**, with embedded **TradingView live charts (1D candles)**, multi-unit & gold purity (24K / 916 / 750) calculator, portfolio P&L tracking, price alerts, and a presence-aware Free-Tier Safe refresh engine.

## Quick Deploy to GitHub Pages (Free)

1. Create a new repository on GitHub (e.g., `metalpulse`).
2. Unzip `metalpulse-github.zip` and upload all files (`index.html`, `manifest.json`, `.gitignore`, `config.example.js`, `README.md`, and the `assets/` folder) to the repository root.
3. Go to **Settings → Pages → Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)` → click **Save**.
4. Wait ~1 minute and open your live URL (`https://<your-username>.github.io/<repo-name>/`).

## Private Twelve Data API Key (Safe for Family Use)

- **Never commit your API key to GitHub.**
- Once your site is live, each family member simply opens the URL, taps **API Key** in the top bar, and pastes the Twelve Data key once. It is saved privately in their own browser's `localStorage`.
- Auto-refresh is automatically locked to a **Free-Tier Safe** schedule (**2 min active / 5 min idle / paused in background**, capped at **750 / 800 daily credits**) so you stay within Twelve Data's $0 Basic plan.
- For local testing on your own PC, you can optionally copy `config.example.js` to `config.js` (already listed in `.gitignore`) and add your key there.

## Install on Phone (Like a Native App)

- **iPhone (Safari):** Open your GitHub Pages link → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** Open the link → tap **⋮ Menu** → **Add to Home screen / Install app**.
