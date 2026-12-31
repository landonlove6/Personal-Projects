# Midnight mix

New Year's Eve party game for 3 to 8 players on one phone, laptop or TV. Open `index.html` in a browser.

- Questions, dares, hot takes and charades words are the lists near the top of the script (`TRIVIA`, `TAGS`, `THINGS`, `LIKELY`, `BOMBS`, `ORDER`, `DARES`, `TAKES`, `ACTS`, `DRINKS`, `SIP`). In `TRIVIA`, the first answer is the correct one. In `ORDER`, items are listed in the correct order.
- `CATS` sets how often each challenge comes up (`w`).
- Midnight follows the clock on the device running the game.
- Keep the `img` folder next to `index.html`.

Photos (CC BY 2.0, cropped and darkened): Anthony Quintano, Paul Mannix, Jere Keys, Clare Wilkinson, jqpubliq. Links are under "Photo credits" on the setup screen.

## Phones as controllers

Serve the folder from a web host such as GitHub Pages, open the page on the laptop, choose **Connect phones** and scan the QR code. Phones and laptop talk through a free public MQTT relay. Messages are encrypted with a key that is only in the QR link.
