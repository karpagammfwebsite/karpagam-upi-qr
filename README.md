# Karpagam Finance — UPI QR Code Generator

Standalone, offline-capable single-file web app (`index.html`) that generates HDFC UPI QR codes and payment cards from a Loan Number.

## UPI Format & Fixed Parameters

For Loan Number `2020`:

- **UPI ID (`pa`)**: `1karpagam2020@hdfcbank` (`1karpagam<loan_number>@hdfcbank`)
- **Payee Name (`pn`)**: `KARPAGAM HIRE PURCHASE AND FINANCE P LTD`
- **Currency (`cu`)**: `INR`
- **Merchant Category Code (`mc`)**: `7322`
- **Optional fields**: Amount (`am`), Customer WhatsApp mobile number, and Transaction Note (`tn`)

## Running Locally

Open `index.html` directly in any modern browser (Chrome, Safari, Edge, Firefox). No internet connection, server, or installation is required.

## Hosting on GitHub Pages (Recommended)

Because `index.html` is completely self-contained with zero external dependencies, it deploys to GitHub Pages with no build step:

1. Create a new repository on GitHub (e.g. `karpagam-upi-qr`).
2. Upload `index.html` (and optionally this `README.md`) to the `main` branch, or push from your terminal:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add standalone UPI QR generator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In the GitHub repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. After ~1 minute, your app will be live at `https://<your-username>.github.io/<your-repo>/` over HTTPS (which also enables one-click clipboard QR image copying and mobile WhatsApp file sharing).

> **Note on Google Drive:** Google Drive does not host `.html` files as live web pages (it previews the source code or prompts to download). You can still store `index.html` on Google Drive so staff can download it and open it locally in their browser.
