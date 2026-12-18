# Marvel Word Guesser ("Wheel of Success")

A Marvel-themed, mobile-first word guessing game in the style of a TV game show. It's written in **object-oriented vanilla JavaScript (ES6 classes)** and styled with a modular **SCSS** architecture.

**[Play the live demo →](https://marvel-word-guesser.netlify.app/)**

![Game start screen](screenshots/start-screen.png)

---

## Overview

The player guesses a hidden Marvel phrase one letter at a time with an on-screen keyboard. Correct letters flip into view. Each wrong guess costs one of five Captain America shield "lives". Uncover the whole phrase to win, or lose all five shields and the game is over. Either way, one click starts a new round with a fresh random phrase.

This started as Project 6 of the Treehouse Front End Web Development Techdegree. I later refactored the JavaScript from ES5 functions to ES6 classes.

![Gameplay with letters revealed and one life lost](screenshots/gameplay.png)

## Tech stack

| Layer | Used for |
| --- | --- |
| **HTML5** | Game board, overlay screens, on-screen keyboard of `<button>` elements |
| **SCSS** | Modular partials, mixins, variables and placeholders, compiled to `css/styles.css` |
| **CSS3** | Transitions and 3D transforms for the letter reveal, flexbox layout |
| **JavaScript (ES6)** | Game logic in two classes, event delegation, DOM building |
| **ESLint** | Code style and error checks (`.eslintrc.js`) |

## How it's built

### Object-oriented JavaScript
The logic lives in `js/app.js` in two classes:

- **`Variables`** gathers the DOM references and the phrase list in one place.
- **`UI`** holds the game's behavior:
  - `getRandomPhraseAsArray()` picks a phrase and splits it into characters
  - `addPhraseToDisplay()` builds an `<li>` for each character, marking letters and spaces
  - `checkLetter()` reveals every match for the chosen key
  - `checkWin()` shows the win or lose overlay
  - `resetGame()` clears the board, keyboard and lives for a new round

### Event delegation for the keyboard
One click listener on the `#qwerty` container handles all 26 keys. It checks that the click came from a `<button>`, disables that key so it can't be pressed twice, and either reveals letters or takes away a life.

```js
document.querySelector("#qwerty").addEventListener("click", (e) => {
  if (e.target.tagName === "BUTTON") { /* mark chosen, check letter, check win */ }
});
```

### SCSS architecture
Styles are split into small partials and pulled together by index files:

```
scss/
├── utilities/   # _variables, _mixins (flex_me, mq, grayscale), _placeholders
├── base/        # _normalize, _base
└── components/  # _layout, _buttons, _images, phrase
```

A custom `mq()` mixin keeps breakpoints consistent, and a `flex_me()` mixin keeps flexbox layouts short.

### Animation
Revealed letters spin into place with a `rotateY(360deg)` transform and a 0.5s transition. Buttons and images ease on hover.

### Mobile first

<img src="screenshots/mobile.png" alt="The game on a phone-sized screen" width="300">

## Project structure

```
web-game-show-app/
├── index.html
├── js/app.js            # Game logic (ES6 classes)
├── scss/                # Source styles (partials)
├── css/styles.css       # Compiled CSS
├── images/              # Backgrounds and shield icons
└── .eslintrc.js
```

## Run it locally

```bash
git clone https://github.com/BrianJ-27/web-game-show-app.git
cd web-game-show-app
# Open index.html in a browser.
# To edit styles, compile scss/styles.scss to css/styles.css with Sass:
sass scss/styles.scss css/styles.css --watch
```

## What this project shows

- Turning procedural code into clean, reusable ES6 classes
- Event delegation and DOM building without a framework
- A maintainable SCSS structure with mixins and partials
- Mobile-first design with CSS transitions and transforms

---

*Marvel names and imagery belong to their owners. This is a fan-made learning project.*
