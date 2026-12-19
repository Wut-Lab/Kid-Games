# Truck Match

A memory matching game for toddlers (about 2 to 4 years old). Flip two cards at a time to find pairs of trucks, heavy machinery and other vehicles. There's no timer and no way to lose.

![Truck Match main menu](thumb.jpg)

## Play

Open [`index.html`](index.html) in any modern browser. It works with a mouse, touch or keyboard, on computers, tablets and phones, upright or sideways.

## What's in it

- **Ten vehicles:** fire truck, excavator, bulldozer, tractor, monster truck, dump truck, crane, ice cream truck, police car and cement mixer, drawn as shaded toy-like 2.5D pictures.
- **Three board sizes:** Small (6 cards), Medium (12) and Big (20). The grid turns to fit the screen.
- **Matching a pair:** the vehicle drives across the screen big, plays its own sound (siren, horn, engine, jingle) and says its name. A wrong pair wiggles and flips back with a soft "uh-oh".
- **Winning:** confetti, a parade of all the vehicles, and a new sticker or trophy.
- **Music:** a cheerful 5-minute song, made live by the browser, that loops without a gap.
- **Vibration:** on Android phones, and on iPhones running iOS 18 or newer.
- **Trophy book:** 31 stickers to collect.
  - **My trucks (10):** earned the first time a vehicle is matched. It turns gold after 10 matches.
  - **Site stickers (12):** one new sticker for each win.
  - **Trophies (9):** for 1, 5, 10, 25, 50 and 100 wins, and for finishing each board size.
- **Games won counter** on the main menu and win screen.

## For grown-ups

- **Music** and **Sound** buttons are in the top corner. Sound also turns off the spoken names and vibration.
- **Dad Lock** (the full screen button) keeps little hands in the game:
  - Choose "Full screen + Dad Lock" and set a 4-digit PIN by typing it twice.
  - Leaving full screen any way other than the PIN brings up a lock screen until the PIN is entered.
  - Three wrong PINs start a 10-second wait.
  - "Forgot PIN?" asks a multiplication question. Answering it turns the lock off and clears the PIN.
  - The lock stays on after a page reload. On desktop Chrome and Edge, Esc also has to be held down.
  - Browsers always let people leave full screen somehow (for example the tab switcher), so this slows kids down rather than trapping them.
  - iPhones don't allow full screen for web pages, so the button is hidden there.
- **Saved data** (settings, games won, stickers, the PIN as a hash) stays in this browser on this device only, under the `localStorage` key `tm-save`.

## Credits

All art, music and sound effects are generated in code by the game itself. Font: [Fredoka](https://fonts.google.com/specimen/Fredoka) (SIL Open Font License). The Dad Lock is adapted from Dino Match.
