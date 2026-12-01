# Sunrise Connect: mobile platform prototype

Design 131 final project (RV Nomads × Sunrise Senior Living). A clickable prototype of the mobile platform from our solutions section.

## Screens

| Tab | Solution | Design principle |
| --- | --- | --- |
| Profile | A. User profiles | Build 02: make hobbies, past careers and interests visible |
| People | A. User profiles (“You both…” common ground) | Build 02 |
| Portal | B. Transfer portal (form → swap found) | Maintain 02: an easy way to leave |
| Stays | C. Short-term stays at another campus | Maintain 01: residents organize visits to family |

Static PNGs of every screen are in `screenshots/`.

## Run it

It's one self-contained file. Open `index.html` in a browser.

- Jump to a screen with a hash: `index.html#profile`, `#people`, `#portal`, `#portal-match`, `#stays`
- Add `?shot=1` to hide the background and hint, for clean screenshots

## Regenerate the screenshots (optional)

With Chrome installed:

```bash
for v in profile people portal portal-match stays; do
  google-chrome --headless=new --hide-scrollbars --force-device-scale-factor=2 \
    --default-background-color=00000000 --window-size=410,860 \
    --screenshot=screenshots/screen-$v.png "file://$PWD/index.html?shot=1#$v"
done
```

## Notes for editing

- All styles are in the `<style>` block at the top; colors are CSS variables in `:root`.
- Each screen is a `<section class="view" id="v-…">`. The tab bar switches between them.
- Residents shown (Linda, Ray, Joan, Sarah) are made up, loosely based on our interviews.
- "Sunrise Connect" is a placeholder name.
