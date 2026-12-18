---
name: quarto-quizdown
description: >
  Use when a user wants to embed interactive quizzes in a Quarto HTML document
  using the quarto-quizdown extension and quizdown markdown syntax.
---

## Overview

**quarto-quizdown** embeds interactive quizzes in Quarto HTML documents. It bundles [quizdown-js](https://github.com/bonartm/quizdown-js) v0.6.0 (archived upstream in Nov 2025, unchanged here) and adds a per-question **Check answer** button, keyboard shortcuts, light/dark mode support, and a customizable footer. Supports multiple-choice, single-choice and sequence questions.

Install with:
```bash
quarto add parmsam/quarto-quizdown
```

Requires Quarto >= 1.6.0 and an HTML-based output format (standard HTML or RevealJS). Does not work with PDF or other non-HTML formats.

Because quizdown-js is archived, features it never finished (per-question options, new question types) are not available — don't suggest them.

## Document Setup

Add to the YAML header:

```yaml
filters:
  - quizdown
```

## Writing Quizzes

Wrap quiz content in a `quizdown` (or `{quizdown}`) fenced code block. Each code block is one independent quiz; a document can have as many as needed.

- Each question starts with a heading. The level (`#`, `##`, `###`) makes no visual difference.
- Text, code or images between the heading and the answers form the question body.
- The answer list sets the question type.

| Type | Answer list |
|---|---|
| Multiple choice (one or more correct) | Unordered task list: `- [x]` / `- [ ]` |
| Single choice (exactly one correct) | Ordered task list: `1. [x]` / `1. [ ]` |
| Sequence (put items in order) | Ordered list without checkboxes |

**Multiple choice** — mark every correct answer with `[x]`:
````markdown
```quizdown
# Mutable Python types

Which of these Python types are mutable? Select all that apply.

- [x] `list`
- [x] `dict`
- [x] `set`
- [ ] `tuple`
- [ ] `str`
```
````

**Single choice** — numbered list, one `[x]`. Every item can be numbered `1.`:
````markdown
```quizdown
# What is the capital of Germany?

1. [ ] Frankfurt
1. [x] Berlin
1. [ ] Hamburg
```
````

Use single choice (not multiple choice) whenever a question has exactly one correct answer.

**Sequence** — write items in the correct order, no checkboxes. Readers see them shuffled and drag into order. Sequence answers are always shuffled regardless of `shuffle_answers`.
````markdown
```quizdown
# Put the days in order!

1. Monday
2. Tuesday
3. Wednesday
```
````

## Hints and Answer Comments

- **Hint:** a blockquote between the question and the answers. Revealed with the 💡 button (greyed out when there is no hint).
- **Answer comment:** a blockquote indented four spaces under an answer. Shown on the results page only if the reader chose that answer.

```markdown
## The sound of dog

What do dogs sound like?

> Some hint

1. [ ] `self.sound = "meow"`
    > That's a cat!
1. [x] wuff
```

## Formatting, Code, Images and Math

Questions, answers and hints accept normal markdown: bold, italics, inline code, links, images (`![](url)`). Code blocks get syntax highlighting; `$...$` and `$$...$$` render with KaTeX.

A code block inside a quiz must use a different fence from the outer `quizdown` block, or Quarto ends the quiz early. Use `~~~` inside:

````markdown
```quizdown
# Python Lists

What is the value of `x[2]`?

~~~python
x = [2, 3, 4]
x[2] = 4
print(x[2])
~~~

1. [ ] 3
1. [x] 4
```
````

Alternatively, give the outer block a four-backtick fence and keep three backticks inside.

## Quiz Options

Put a YAML block between `---` lines at the very top of the `quizdown` block, before the first question:

````markdown
```quizdown
---
primary_color: orange
shuffle_answers: false
---

# First question...
```
````

| Option | Default | What it does |
|---|---|---|
| `primary_color` | `steelblue` | Accent color for progress bar, selected answers, buttons |
| `secondary_color` | `#f2f2f2` | Background of the answers |
| `text_color` | `black` | Text color of the answers |
| `shuffle_answers` | `true` | Shuffle each question's answers |
| `shuffle_questions` | `false` | Shuffle question order (on page load, not on reset) |
| `nQuestions` | all | Show this many random questions; only with `shuffle_questions: true` |
| `locale` | browser language | `en`, `de`, `fr` or `es` |
| `check_answers` | `true` | Show the Check answer button (extension feature) |
| `footer` | `quizdown` | Footer text, or `false` to hide (extension feature) |

Color and shuffle options also accept camelCase (`primaryColor`, `shuffleAnswers`). `nQuestions` and `locale` work only in the spelling shown.

**Per-question options are not supported.** An options block placed after a question heading is ignored by the bundled quizdown-js 0.6.0; only the top-of-quiz block applies. To give one question different settings, put it in its own `quizdown` block.

## Check Answer Button

Each quiz shows a **Check answer** button so readers can grade the current question immediately; feedback clears when the answer changes or they navigate. End-of-quiz results still work. The button uses `primary_color` with automatically chosen black/white text, and is translated per the quiz `locale`.

Turn it off for the whole document:

```yaml
quizdown:
  check-answers: false
```

Or per quiz with `check_answers: false` (or `true`) in the quiz's options block; this overrides the document setting.

## Footer

Each quiz shows a small **quizdown** footer linking to quizdown-js. Change or hide it for the whole document:

```yaml
quizdown:
  footer: "Chapter 3 review"   # or false to hide
```

Or per quiz with `footer:` in the options block (overrides the document setting). Custom footer text is plain text, without a link.

## Keyboard Shortcuts

Once a reader clicks into a quiz or tabs to it:

| Key | Action |
|---|---|
| ← / → | Previous / next question |
| 1–9 | Toggle that answer (multiple/single choice) |
| Enter | Check answer |
| H | Show the hint |

Shortcuts apply only to the active quiz; clicking outside it releases them so arrow keys scroll the page. Ignored while Ctrl/Cmd/Alt is held.

## Light and Dark Mode

Quizzes follow Quarto's light/dark theme toggle automatically. In dark mode, secondary and text colors are overridden for readability (primary color is kept), and code blocks switch to dark colors. To give readers a toggle, set both themes:

```yaml
format:
  html:
    theme:
      light: cosmo
      dark: darkly
```

## Using with RevealJS

The quizdown widget is sized for a full browser viewport and will overflow a RevealJS slide without a CSS fix. Add a custom CSS file with:

```css
.reveal .quizdown {
  font-size: 0.65em;
  max-height: 75vh;
  overflow-y: auto;
  width: 100%;
  box-sizing: border-box;
}
```

Reference it and enable `scrollable: true` — without it, RevealJS clips the slide and `overflow-y: auto` has no effect:

```yaml
format:
  revealjs:
    scrollable: true
    css: custom.css
filters:
  - quizdown
```

## Resources

- Live demo: <https://parmsam.github.io/quarto-quizdown/>
- quizdown-js [syntax](https://github.com/bonartm/quizdown-js/blob/main/docs/syntax.md) and [options](https://github.com/bonartm/quizdown-js/blob/main/docs/options.md) docs
- [Quizdown live editor](https://bonartm.github.io/quizdown-live-editor/)
