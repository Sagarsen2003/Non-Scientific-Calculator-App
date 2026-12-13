<div align="center">

<img src="./logo.png" alt="Non-Scientific Calculator App Logo" width="88" />

# 🧮 Non-Scientific Calculator App

**Glassmorphic Browser Calculator for Everyday Arithmetic with Instant Expression Evaluation, Backspace Editing, and Syntax Error Handling**

Built with vanilla **HTML5**, **CSS3**, and **JavaScript** — featuring a frosted-glass (`backdrop-filter: blur(10px)`) keypad over a mountain landscape backdrop, real-time expression display, chained calculations, and graceful `Error` recovery without page reloads.

### [Live Demo — Open Calculator App](https://sagarsen2003.github.io/Non-Scientific-Calculator-App/)

[![Live Site](https://img.shields.io/badge/LIVE_DEMO-Calculator_App-FF9100?style=for-the-badge&logo=githubpages&logoColor=white)](https://sagarsen2003.github.io/Non-Scientific-Calculator-App/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Working Site & Interactive Walkthrough

> **Live Website:** https://sagarsen2003.github.io/Non-Scientific-Calculator-App/  
> Live browser capture showing expression entry (`78+23`), removing the trailing digit with **DEL** and correcting it (`78+22`), evaluating with **=** (`100`), chaining division (`/4=` → `25`) and decimal multiplication (`*1.5=` → `37.5`), clearing via **AC**, catching an invalid expression (`5++=` → `Error`), and resetting back to `0`.

<div align="center">
  <img src="./docs/demo/calculator-demo.gif" alt="Non-Scientific Calculator App Interactive Walkthrough Demo" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Initial Calculator UI</strong><br />
      <img src="./docs/screenshots/01-initial-state.png" alt="Initial frosted-glass calculator interface displaying 0 placeholder over mountain backdrop" />
    </td>
    <td width="50%" align="center">
      <strong>Expression Entry &amp; Hover Highlight</strong><br />
      <img src="./docs/screenshots/02-expression-entry.png" alt="Calculator displaying 12+8*3 with orange hover highlight on button 3" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Evaluated Result</strong><br />
      <img src="./docs/screenshots/03-evaluated-result.png" alt="Calculator displaying 36 after evaluating 12+8*3" />
    </td>
    <td width="50%" align="center">
      <strong>Syntax Error Handling</strong><br />
      <img src="./docs/screenshots/04-error-handling.png" alt="Calculator showing Error after submitting invalid expression 5++" />
    </td>
  </tr>
</table>

<details>
<summary><strong>View Mobile Viewport Layout (390×844)</strong></summary>
<br />
<div align="center">
  <img src="./docs/screenshots/05-mobile-responsive.png" alt="Calculator interface rendered at 390x844 mobile viewport" width="340" />
</div>
</details>

---

## How It Works

The calculator runs completely client-side in the browser. All button interactions are handled in [`script.js`](./script.js), bound to the 20-button grid and read-only `#inputBox` inside [`index.html`](./index.html), and styled with translucent glassmorphism in [`style.css`](./style.css).

### Step-by-Step Working

1. **DOM Binding & State Initialization**
   - Selects the display `<input type="text" placeholder="0" id="inputBox" readonly />` into `inputDisplay`.
   - Collects all `<button>` elements via `document.querySelectorAll("button")`, converts the `NodeList` to `buttonsArray` with `Array.from(buttons)`, and initializes `let str = ""` to hold the current expression.
2. **Digit, Decimal & Operator Entry (`else` branch)**
   - Clicking any number (`0`–`9`, `00`), decimal point (`.`), or arithmetic operator (`/`, `%`, `*`, `-`, `+`) appends `e.target.innerHTML` to `str` (`str += e.target.innerHTML`) and writes the updated string to `inputDisplay.value`.
3. **Single-Character Delete (`DEL`)**
   - Clicking **DEL** removes the last character from an active expression string using `str = str.substring(0, str.length - 1)` and refreshes `inputDisplay.value`.
4. **All Clear (`AC`)**
   - Clicking **AC** resets `str = ""` and sets `inputDisplay.value = ""`, allowing the `"0"` input placeholder to reappear.
5. **Expression Evaluation & Error Recovery (`=`)**
   - Clicking **=** executes `str = eval(str)` inside a `try ... catch` block and displays the computed result in `inputDisplay.value` (honoring standard operator precedence such as `*` and `/` before `+` and `-`).
   - Subsequent operator or digit clicks convert `str` back via string concatenation (`+=`), enabling immediate chained calculations on the previous result.
   - If the expression is syntactically invalid (such as `5++`), the `catch` block displays `"Error"` in `inputDisplay.value` and resets `str = ""` so the next button press starts fresh.
6. **Glassmorphic UI & Hover Feedback (`style.css`)**
   - Centers `.calculator` over [`mountain.jpg`](./mountain.jpg) (`background-size: cover`) using Flexbox (`100vh`), applying `backdrop-filter: blur(10px)` and semi-transparent dark controls.
   - Highlights `AC` and `DEL` text in orange (`rgba(255, 145, 0, 0.863)`), styles `.eqalBtn` (`=`) with a solid orange fill, and illuminates any hovered button in the same orange accent (`button:hover`).

### Behavior Summary

| Button / Action | Condition in `script.js` | Display &amp; State Outcome |
| :--- | :--- | :--- |
| `0`–`9`, `00`, `.`, `/`, `%`, `*`, `-`, `+` | Default `else` branch | Appends `e.target.innerHTML` to `str` and updates `#inputBox` |
| **DEL** | `e.target.innerHTML === "DEL"` | Trims last character via `str.substring(0, str.length - 1)` while editing an expression |
| **AC** | `e.target.innerHTML === "AC"` | Sets `str = ""` and clears `#inputBox` (shows placeholder `0`) |
| **=** (valid expression) | `try { str = eval(str); ... }` | Computes result (supports precedence, decimals, modulo) and displays it in `#inputBox` |
| **=** (invalid expression) | `catch (error)` | Displays `"Error"` in `#inputBox` and resets `str = ""` |

### Logic Flow

```mermaid
flowchart TD
    A["Page loads: str = '' and #inputBox shows placeholder '0'"] --> B["User clicks any calculator button"]
    B --> C{"Which button was clicked?"}
    C -- "DEL" --> D["str = str.substring(0, str.length - 1) and update display"]
    C -- "AC" --> E["Reset str = '' and clear display to placeholder '0'"]
    C -- "=" --> F{"try eval(str) succeeds?"}
    F -- "Yes" --> G["Store result in str and render in #inputBox"]
    F -- "No (syntax error)" --> H["catch block shows 'Error' and resets str = ''"]
    C -- "Digit, '.', '00', or operator" --> I["Append e.target.innerHTML to str and update #inputBox"]
```

---

## Key Features

- **Frosted-Glass UI**: Semi-transparent `.calculator` card with `backdrop-filter: blur(10px)` layered over a scenic mountain background ([`mountain.jpg`](./mountain.jpg)).
- **Complete 20-Button Keypad**: Includes digits `0`–`9`, double-zero (`00`), decimal point (`.`), arithmetic operators (`+`, `-`, `*`, `/`, `%`), `DEL`, `AC`, and `=`.
- **Chained Calculations**: Continue applying operators directly after evaluating with `=` without re-entering the previous result.
- **Interactive Hover States**: High-contrast orange (`rgba(255, 145, 0, 0.863)`) hover highlight across all buttons and accent styling for `AC`, `DEL`, and `=`.
- **Built-In Error Guard**: Safely catches malformed expressions in `try ... catch`, displaying `Error` while resetting internal state cleanly.
- **Zero External Dependencies**: Pure HTML5, CSS3, and ES6+ JavaScript — runs directly in any modern browser.

---

## Project Structure

```text
Non-Scientific-Calculator-App/
├── .github/
│   └── workflows/
│       └── deploy.yml                 # GitHub Pages static deployment workflow
├── .vscode/
│   └── settings.json                  # Live Server port configuration (5501)
├── docs/
│   ├── demo/
│   │   └── calculator-demo.gif        # Animated walkthrough of input, DEL, chaining, AC & Error
│   └── screenshots/
│       ├── 01-initial-state.png       # Initial frosted-glass calculator interface (0 placeholder)
│       ├── 02-expression-entry.png    # Expression 12+8*3 with active button hover highlight
│       ├── 03-evaluated-result.png    # Evaluated result (36) in #inputBox
│       ├── 04-error-handling.png      # Error state displayed for malformed syntax (5++=)
│       └── 05-mobile-responsive.png   # Mobile viewport capture (390×844)
├── favicon.svg                        # Scalable vector browser tab icon logo
├── favicon.ico                        # Multi-resolution ICO favicon (16x16, 32x32, 48x48)
├── favicon-32x32.png                  # 32x32 PNG browser tab icon
├── logo.png                           # 256x256 app icon & Apple touch icon
├── index.html                         # Favicon links, read-only #inputBox & 5×4 button grid
├── style.css                          # Glassmorphism styling, mountain backdrop & hover states
├── script.js                          # Button click listeners, DEL/AC logic & eval() error handling
├── mountain.jpg                       # Full-viewport mountain & hot-air balloon background image
└── README.md                          # Project documentation, live demo & working guide
```

> **Note:** Input is pointer/click-driven via the on-screen keypad (`#inputBox` has the `readonly` attribute).

---

## Getting Started

### Launch Online

- **Live App:** [sagarsen2003.github.io/Non-Scientific-Calculator-App](https://sagarsen2003.github.io/Non-Scientific-Calculator-App/) (deployed automatically from `main` via [deploy.yml](./.github/workflows/deploy.yml))

### Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, or Safari)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/Non-Scientific-Calculator-App.git
cd Non-Scientific-Calculator-App

# 2. Option A: Open index.html directly in your browser
#    (or Option B: Serve locally on port 8000, or use VS Code Live Server on port 5501)
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser (or open [`index.html`](./index.html) directly).

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)

*Built with vanilla HTML5, CSS3, and JavaScript.*
