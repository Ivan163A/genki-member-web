# Genki Member Web (Privacy-Safe Test Build)

A single-file offline-capable replication of the Genki Sushi HK member area and the 「我的二維碼」 modal popup with steamer-stack animation.

## Privacy Note

- **No real member data is stored in this repository.** Default placeholder values (`0000000000`, `會員`, `會`, `0`) are rendered on public load.
- Configure your own profile strictly on-device via URL hash fragment (never sent to GitHub servers):
  ```
  https://<user>.github.io/genki-member-web/#m=YOUR_ID&n=NAME&s=SURNAME&p=POINTS&msg=5&exp=2027-01-31
  ```
- Values are saved only to browser `localStorage` and the `#...` fragment is immediately stripped from the address bar.
- Tap the top-right gear icon (⚙) to edit local settings, reset to demo values, or download a self-contained offline single-file HTML copy.
