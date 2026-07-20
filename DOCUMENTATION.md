# Typing Test — Full Documentation

A beginner-friendly typing test built with **plain HTML, CSS and JavaScript** — no
frameworks, no build tools. This document explains *how every piece works*, with a
focus on the two questions people always ask:

1. **How is "typing over the text" implemented?**
2. **How does a wrong letter turn red?**

Read this alongside the code — every function is explained below.

---

## 1. The big picture

The app has three files, each with one job:

| File | Job | Answers the question |
|------|-----|----------------------|
| `index.html` | **Structure** — the elements on the page | *What is on the page?* |
| `style.css` | **Appearance** — colours, fonts, layout | *How does it look?* |
| `script.js` | **Behaviour** — the logic that reacts to typing | *What does it do?* |

The flow when you use it:

```
Page loads  ->  startTest() builds random words
Words shown ->  each letter becomes its own <span>
You type    ->  hidden input catches keystrokes
              ->  handleTyping() compares your text to the target
              ->  each letter is coloured (white = right, red = wrong)
              ->  timer + WPM + accuracy update
Text done   ->  timer stops
```

---

## 2. The core idea (read this first)

**Every character on screen is wrapped in its own `<span>`.**

That single decision is what makes the whole thing work. Instead of showing the
sentence as one plain block of text, we split it into individual letters:

```
"the cat"   ->   <span>t</span><span>h</span><span>e</span>
                 <span> </span><span>c</span><span>a</span><span>t</span>
```

Because each letter is a separate element, we can **colour them one at a time**.
Letter 0 can be white, letter 1 can be red, letter 2 can have a caret — all
independently. If the whole sentence were one element, we could only colour *all*
of it or *none* of it.

So the mental model is:

> The visible text and the text you type are **two separate things**. Typing does
> not change the visible letters — it changes their **colour** by comparing them,
> position by position.

---

## 3. `index.html` — the structure

### 3.1 The `<body>` and the theme

```html
<body data-theme="dark">
```

`data-theme` is a **custom attribute**. We invented the name — HTML lets you add
`data-*` attributes to store your own information. CSS reads it to pick a colour
set, and JavaScript flips it to switch themes. This is how the light/dark toggle
works without any complicated code.

### 3.2 The stats line

```html
<span class="stat"><b id="wpm">0</b> wpm</span>
```

Each stat has an `id` (`wpm`, `accuracy`, `timer`). An `id` is a **unique name** for
an element. JavaScript uses it to find that exact element and change its number.

### 3.3 The quote box

```html
<div class="quote" id="quote"></div>
```

Notice it is **empty**. We do *not* write the words in the HTML. JavaScript fills it
at runtime with all those `<span>` letters. Leaving it empty means the words can be
random and can change on every restart.

### 3.4 The hidden input — the clever bit

```html
<input id="input" class="hidden-input" ... />
```

This is a normal text input, but CSS hides it off-screen. **This is what actually
records your typing.** You never see it or click it directly — clicking anywhere on
the page moves the keyboard focus into it (see `script.js`). This gives the clean
"just start typing" feel of a real typing app, with no visible text box.

### 3.5 The buttons and the script tag

```html
<button id="restart" class="button">restart</button>
...
<script src="script.js"></script>
```

The `<script>` is the **last** thing in the body on purpose: by the time it runs, all
the HTML above already exists, so the code can safely find every element.

---

## 4. `style.css` — the appearance

### 4.1 Two colour sets = two themes

Colours are stored as **CSS variables** (names starting with `--`). We keep two
groups: one for dark, one for light.

```css
[data-theme="dark"]  { --bg: #111420; --text: #d1d0c5; --error: #ca4754; ... }
[data-theme="light"] { --bg: #eaeaea; --text: #2c2e34; --error: #d64550; ... }
```

`[data-theme="dark"]` is an **attribute selector** — it means "the element whose
`data-theme` is `dark`". Everything below uses `var(--name)` to read a colour, e.g.
`color: var(--text);`. When JS changes `data-theme` on the body, every `var(...)`
instantly points at the other colour set. **That is the entire theme system.**

### 4.2 The colour-per-state classes

These three classes are the visual half of the compare logic. JavaScript adds and
removes them; CSS just says what each one looks like:

```css
.quote .correct { color: var(--text); }   /* right letter -> white   */
.quote .wrong   { color: var(--error); }   /* wrong letter -> RED     */
.quote .current {                          /* the letter you're on    */
  border-left: 2px solid var(--caret);
  animation: blink 1s step-end infinite;
}
```

**This is where "wrong letter turns red" visually happens.** The `.wrong` class sets
the text colour to the error variable (a red). JavaScript decides *which* letters get
the `.wrong` class; CSS decides *what `.wrong` looks like*. The two work together.

### 4.3 The blinking caret

```css
@keyframes blink { 50% { border-color: transparent; } }
```

`@keyframes` defines an animation. Here, halfway through each cycle the caret's border
becomes transparent, so the caret appears to blink on and off. The `.current` class
attaches a left border and runs this animation forever (`infinite`).

### 4.4 Hiding the input the *safe* way

```css
.hidden-input { position: absolute; left: -9999px; opacity: 0; }
```

We push the input far off-screen instead of using `display: none`. A `display: none`
element cannot receive keyboard focus on some phones, which would break typing on
mobile. Moving it off-screen keeps it focusable but invisible.

### 4.5 Why a monospace font?

```css
font-family: 'Roboto Mono', 'Courier New', monospace;
```

In a monospace font every character is the **same width**. So as letters change colour
nothing shifts sideways — the text stays perfectly still while you type. A normal font
would make letters jiggle as they recolour.

---

## 5. `script.js` — the behaviour (every function explained)

### 5.1 The data at the top

```js
const wordPool = ["the", "and", "for", ...];   // words we pick from
const WORD_COUNT = 30;                          // how many per test
```

`wordPool` is an **array** (a list). `WORD_COUNT` is written in capitals by convention
to signal it is a fixed setting you can tweak.

Then we grab every element we need once, by its `id`:

```js
const quoteElement   = document.getElementById("quote");
const inputElement    = document.getElementById("input");
// ...and so on for the buttons and stats
```

And a few values that change during play, declared with `let`:

```js
let currentQuote = "";    // the target text for this round
let startTime    = null;  // when typing began (null = not started)
let timerId      = null;  // handle to the running clock
```

`const` = never reassigned. `let` = can change. `null` is a deliberate "nothing yet".

---

### 5.2 `makeRandomText()` — build a random sentence

```js
function makeRandomText() {
  const chosen = [];
  for (let i = 0; i < WORD_COUNT; i++) {
    const index = Math.floor(Math.random() * wordPool.length);
    chosen.push(wordPool[index]);
  }
  return chosen.join(" ");
}
```

- `Math.random()` gives a decimal from 0 up to (but not including) 1.
- Multiply by `wordPool.length` and `Math.floor()` (round down) to get a valid list
  position, e.g. `0`–`63`.
- `chosen.push(...)` adds that word to our list.
- `chosen.join(" ")` glues the list into one string with spaces between words.

**Returns:** a string like `"the cat and for you..."`.

---

### 5.3 `startTest()` — set up (or reset) a round

```js
function startTest() {
  currentQuote = makeRandomText();

  quoteElement.innerHTML = "";
  for (const character of currentQuote) {
    const span = document.createElement("span");
    span.textContent = character;
    quoteElement.appendChild(span);
  }

  quoteElement.querySelector("span").classList.add("current");

  inputElement.value = "";
  wpmElement.textContent = "0";
  accuracyElement.textContent = "100";
  timerElement.textContent = "0";

  clearInterval(timerId);
  timerId = null;
  startTime = null;

  inputElement.focus();
}
```

Step by step:

1. Get a fresh random string.
2. `quoteElement.innerHTML = ""` empties any previous words.
3. The `for...of` loop walks through **each character** of the string. For every one:
   - `document.createElement("span")` makes a new `<span>`.
   - `span.textContent = character` puts the letter inside it.
   - `appendChild` adds it into the quote box.
   - **This loop is what turns the plain string into the coloured, per-letter display.**
4. `querySelector("span")` grabs the *first* span and gives it the `current` class, so
   the caret starts on letter one.
5. Reset the input box and the three stat numbers.
6. `clearInterval(timerId)` stops any old clock; we set `startTime`/`timerId` back to
   `null` so the next test starts fresh and un-timed.
7. `inputElement.focus()` puts the cursor in the hidden input so you can type at once.

**Returns:** nothing — it changes the page directly.

---

### 5.4 `updateTimer()` — tick the clock

```js
function updateTimer() {
  const secondsPassed = Math.floor((Date.now() - startTime) / 1000);
  timerElement.textContent = secondsPassed;
  updateWpm();
}
```

- `Date.now()` is the current time in **milliseconds**.
- `Date.now() - startTime` = how long since typing began, in ms.
- `/ 1000` converts ms to seconds; `Math.floor` drops the decimals.
- Shows the whole seconds, then refreshes WPM so the speed keeps up with the clock.

This runs **once per second** — it is called by `setInterval` (see below). It is *not*
called on load, so before you type the timer just sits at 0.

**Returns:** nothing.

---

### 5.5 `updateWpm()` — calculate typing speed

```js
function updateWpm() {
  if (startTime === null) return;
  const minutes = (Date.now() - startTime) / 1000 / 60;
  if (minutes <= 0) return;
  const words = inputElement.value.length / 5;
  const wpm = Math.round(words / minutes);
  wpmElement.textContent = wpm;
}
```

- First line: if you haven't started typing (`startTime` is still `null`), do nothing.
  This is why there is **no fake/constant speed** before you begin.
- `minutes` = elapsed time converted from ms to minutes.
- **The standard typing-test rule: 5 characters = 1 "word".** So
  `words = charactersTyped / 5`.
- `wpm = words / minutes`, rounded to a whole number.

Because speed is derived from **real elapsed time**, it reflects how fast you are
actually going right now.

**Returns:** nothing.

---

### 5.6 `handleTyping()` — THE heart of the app

This runs on **every single keystroke**. It does the comparison, the colouring, the
caret, the timer start, and the stats. Read it slowly.

```js
function handleTyping() {
  const typed = inputElement.value;
  const letters = quoteElement.querySelectorAll("span");
```

- `typed` = the full string you have typed so far (from the hidden input).
- `letters` = a list of **all the letter spans** on screen.

Now index `0` of `typed` should match span `0`, index `1` should match span `1`, and so
on. **The position lines them up.**

```js
  if (startTime === null && typed.length > 0) {
    startTime = Date.now();
    timerId = setInterval(updateTimer, 1000);
  }
```

**Starting the timer.** Only when (a) it hasn't started yet *and* (b) you've typed at
least one character. `setInterval(updateTimer, 1000)` tells the browser "run
`updateTimer` every 1000 ms". It hands back an id we store in `timerId` so we can stop
it later.

```js
  let correctCount = 0;

  letters.forEach(function (span, index) {
    const typedChar = typed[index];

    span.classList.remove("correct", "wrong", "current");

    if (typedChar == null) {
      if (index === typed.length) {
        span.classList.add("current");
      }
    } else if (typedChar === span.textContent) {
      span.classList.add("correct");
      correctCount++;
    } else {
      span.classList.add("wrong");
    }
  });
```

**This loop is the whole "type over text" + "colour wrong letters red" logic.** For
each letter span, at position `index`:

1. `typed[index]` is the character *you* typed at that same position (or `undefined`
   if you haven't reached it yet).
2. `classList.remove(...)` wipes the previous state so we start clean each keystroke.
3. Then decide the new state:
   - **Not typed yet** (`typedChar == null`): leave it its default muted colour. If this
     is the *first* untyped position (`index === typed.length`), give it `current` so
     the caret sits there.
   - **Typed and matches** (`typedChar === span.textContent`): add `correct` (turns
     white) and count it as right.
   - **Typed but different** (the final `else`): add `wrong` → **CSS colours it red.**
     This is the exact moment a wrong letter becomes red: JS detects the mismatch and
     tags the span, CSS paints it.

> **Key insight:** we compare the *character you typed* with the *character shown at
> the same position*. Same position, two sources of truth. Equal → correct, different
> → wrong. That comparison, repeated for every letter on every keystroke, is the
> entire engine.

```js
  if (typed.length > 0) {
    const accuracy = Math.round((correctCount / typed.length) * 100);
    accuracyElement.textContent = accuracy;
  } else {
    accuracyElement.textContent = "100";
  }

  updateWpm();

  if (typed === currentQuote) {
    clearInterval(timerId);
  }
}
```

- **Accuracy** = correct letters ÷ letters typed × 100, rounded. If nothing is typed
  yet, show 100 (a clean starting value).
- `updateWpm()` refreshes the speed on this keystroke too (not just on timer ticks).
- **Finish check:** if what you typed now equals the whole target, `clearInterval`
  stops the clock — the test is done.

**Returns:** nothing — it updates the page every keystroke.

---

### 5.7 `toggleTheme()` — switch dark / light

```js
function toggleTheme() {
  const current = document.body.getAttribute("data-theme");
  const next = current === "dark" ? "light" : "dark";
  document.body.setAttribute("data-theme", next);
  themeButton.textContent = next === "dark" ? "Light" : "Dark";
}
```

- Read the theme currently on `<body>`.
- `current === "dark" ? "light" : "dark"` is a **ternary** — a compact if/else. "If it
  is dark, become light, otherwise become dark."
- `setAttribute` writes the new theme back. **CSS instantly repaints** because all the
  colours are `var(...)` pointing at whichever `[data-theme=...]` set is active.
- Update the button label to show what the *next* click will do.

**Returns:** nothing.

---

### 5.8 Wiring events + starting up

```js
inputElement.addEventListener("input", handleTyping);

document.addEventListener("click", function () {
  inputElement.focus();
});

restartButton.addEventListener("click", startTest);
themeButton.addEventListener("click", toggleTheme);

startTest();
```

`addEventListener` says "when *this* happens on *that* element, run *this* function":

- `"input"` on the hidden box → `handleTyping` (fires on each keystroke).
- `"click"` anywhere on the page → refocus the hidden input, so you can always type.
- `"click"` on the buttons → restart / toggle theme.

The final `startTest()` call runs once on load to show the first set of words.

---

## 6. Quick reference — every function

| Function | When it runs | What it does |
|----------|--------------|--------------|
| `makeRandomText()` | inside `startTest` | builds a random string of words |
| `startTest()` | on load + on "restart" | shows words as spans, resets stats/timer |
| `updateTimer()` | every second while typing | updates the seconds shown + speed |
| `updateWpm()` | each keystroke + each tick | computes WPM from elapsed time |
| `handleTyping()` | every keystroke | compares text, colours letters, moves caret, updates stats |
| `toggleTheme()` | on theme button click | flips `data-theme` between dark/light |

---

## 7. FAQ

**Q: How is "typing over the text" done?**
The visible text is a row of `<span>` letters. A hidden input records your keystrokes.
On each keystroke we line them up by position (`typed[index]` vs `span[index]`) and
recolour each span. You are never editing the visible text — you are recolouring it.

**Q: How does a wrong letter turn red?**
In `handleTyping()`, when `typed[index] !== span.textContent`, we add the `wrong` class
to that span. In CSS, `.quote .wrong { color: var(--error); }` paints it red. JS
decides *which*, CSS decides *how it looks*.

**Q: Why does the timer stay at 0 at first?**
The timer only starts inside `handleTyping()` after your first keystroke. Speed and
time are meaningless before you begin, so they wait for you.

**Q: How do the themes work with so little code?**
All colours are CSS variables split into a dark set and a light set, keyed by
`data-theme`. `toggleTheme()` just changes that one attribute and everything repaints.

---

## 8. Ideas to extend it (good practice exercises)

- Add a **results card** showing final WPM/accuracy when the text is finished.
- Add **word-count modes** (15 / 30 / 60) with buttons that change `WORD_COUNT`.
- **Save the best WPM** in `localStorage` so it survives a page refresh.
- Prevent typing past the last letter, or block the spacebar from skipping words.
- Add a **sound** or subtle shake on a wrong key.
