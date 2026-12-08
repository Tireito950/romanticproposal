# Romantic Proposal — HTML + CSS only

A no-JavaScript proposal page: welcome screen, the big question with a growing YES button, a kind response if she says no, a celebration with blooming roses, and a love letter in an envelope.

## Folder structure

```
romantic-proposal/
├── index.html
├── style.css
├── images/
│   └── girlfriend.jpg   ← put her photo here
└── README.md
```

## Add her photo

Save her photo as `images/girlfriend.jpg`. A square photo with her face centered looks best in the circular frame. To use a different file name, change the `src` of the `<img>` in `index.html`.

## Run it

Double-click `index.html` to open it in any modern browser. No server or install needed. To share it, upload the folder to Netlify Drop or GitHub Pages and send her the link.

## Personalize

- **Her name:** in `index.html`, change `Hey Beautiful ❤️`.
- **Your name:** replace `[YOUR NAME]` in the letter's closing line.
- **Letter text:** edit the `.l-text` span in `index.html`.
- **Colors and fonts:** edit the variables at the top of `style.css`.

## How the interactions work

Hidden checkboxes at the top of `<body>` hold the state, and each button is a `<label>` for one of them. CSS reads them with `:checked ~ main ...` selectors.

- **Open My Heart** checks `#open`, which swaps the welcome screen for the question.
- **NO** works in steps. Each tap checks the next `#no1`–`#no4` box, shows a new playful message, moves NO, and scales YES up. Hovering NO swells YES a bit more (using `:has()`).
- **Fifth NO tap** checks `#declined` and shows a respectful "That's okay" screen. NO is always a real choice.
- **YES** checks `#yes` and reveals the celebration.
- **The envelope** toggles `#letter` to open and close the letter.

Keyboard users can Tab to each control and press Space. A focus ring appears on the matching button.

## Limits of pure CSS

- There is no background music, because playing audio on demand needs JavaScript.
- Refreshing the page resets everything to the start.
- The `:has()` hover effect needs a 2023+ browser. Older browsers still get the step-by-step growth.
