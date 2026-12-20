# Snow Leopard for Home Assistant

A Home Assistant theme in the style of Mac OS X 10.6.

- **Snow Leopard**: aurora desktop picture behind the cards
- **Snow Leopard Finder**: the same look on a plain light grey background

## Install with HACS

1. In HACS, open the three-dot menu and choose **Custom repositories**. Paste the address of this repository and choose type **Theme**.
2. Open **Snow Leopard Theme** in HACS and choose **Download**.
3. Make sure `configuration.yaml` contains:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

4. Restart Home Assistant, then pick the theme in your user profile.

## Optional: card-mod

[card-mod 4](https://github.com/thomasloven/lovelace-card-mod), loaded under `frontend: extra_module_url:`, adds the metal toolbar, the blue sidebar selection and the window title bars. Without it the toolbar is flat grey.
