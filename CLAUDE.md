# Working in this repo

Personal repo for the rocket science solutions email signatures, hosted on GitHub Pages.

## Rules

- **Always give the raw link.** Whenever you change or mention a signature, give Harold the raw HTML link, not the rendered page, because he pastes the HTML into Spacemail:
  - Harold: https://raw.githubusercontent.com/harold-rss/my-email-signature/main/index.html
  - Jolize: https://raw.githubusercontent.com/harold-rss/my-email-signature/main/jolize.html
  - Raw links only show the merged `main` version. After a change, say they update once the pull request is merged.
- **Always open a pull request** for every change, even though this is a personal repo.
- **Never merge unless Harold says to** ("merge it").

## Files

- `index.html`: Harold's signature
- `jolize.html`: Jolize's signature (same layout)
- `logo.png`: logo, loaded from GitHub Pages. It has about 10px of built-in white margin at display size.

## Style

- Keep all styles inline and use table layout, so email clients render it.
- Accent line colour: `#0078A2`.
- When changing one signature's layout, change the other to match.
