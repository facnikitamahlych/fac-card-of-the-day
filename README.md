# 🔮 FAC Card of the Day

A free, open-source "card of the day" for language learners and anyone who wants a calm start to the day.
Every day you get one card: a short message and one small step. The texts come in **English, Ukrainian and Russian**,
so the card doubles as a tiny daily English lesson.

It comes from the card of the day in the FAC REALITY learning app by Nikita Mahlych, released here as a free standalone page.

## Features
- 33 original cards, written in three languages (EN / UK / RU)
- The same card for everyone on the same day; a new one at local midnight
- Tap-to-flip card, listen in English (browser speech), share or copy
- One HTML file + one JSON file, no build step, no tracking, works offline once loaded

## Use it
Open `index.html` through any static web server, e.g.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main`).

## Add or translate cards
Each card in `cards.json` is one array:

```
[emoji, hue, titleEN, messageEN, stepEN, titleRU, messageRU, stepRU, titleUK, messageUK, stepUK]
```

`hue` (0–360) sets the card colour. Pull requests with new cards or new languages are welcome.

## License
Code: MIT. Card texts: CC BY 4.0, © Nikita Mahlych. See `LICENSE`.
