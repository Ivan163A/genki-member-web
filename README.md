# Genki Member Web (Privacy-Safe Test Build)

A single-file offline-capable member QR page layout and steamer-stack animation preview.

## Privacy Note

- **No real member data is stored in this repository.** The default view renders a placeholder number (`0000000000`).
- To test with your own member info privately on-device, open the page with a URL hash fragment (hash fragments are never sent to GitHub servers):
  ```
  https://<user>.github.io/genki-member-web/#m=YOUR_MEMBER_ID&exp=2027-01-31&tier=SILVER&code=0&b=002
  ```
- On load, the page saves your values only to your browser's `localStorage` and immediately strips the `#...` fragment from the address bar.
- Long-press **「會員號碼」** (or tap **「我的二維碼」** 5 times) to open the local settings dialog, where you can edit values, reset to the demo number, or download a self-contained offline single-file HTML copy.
