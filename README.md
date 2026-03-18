# Border Highlight on Input Focus

Bring your forms to life with a smooth, clean border glow on focus.

This mini project shows how to make an input field feel interactive and modern using only HTML + CSS.

## Why This Project?

- Gives users a clear visual cue while typing
- Improves form usability and accessibility feedback
- Uses lightweight, beginner-friendly CSS only

## Preview

When the input is idle, it has a neutral gray border.
When the input is focused, the border smoothly transitions to green.

## Tech Stack

- HTML5
- CSS3 (pseudo-class `:focus` + transition)

## Project Structure

```text
.
|-- index.html
|-- styles.css
`-- README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/MrEugeene1/Border-Highlight-on-Input-Focus.git
```

2. Open the project folder.
3. Open `index.html` in your browser.
4. Click inside the input field and watch the border animate.

## Core CSS

```css
.input-highlight {
	padding: 10px;
	border: 2px solid #ccc;
	transition: border-color 0.3s ease-in-out;
}

.input-highlight:focus {
	border-color: #4caf50;
}
```

## Customization Ideas

- Change `border-color` on focus to match your brand
- Add `box-shadow` for a glow effect
- Increase transition duration for a softer animation
- Pair with `:hover` styles for better interactivity

## License

Open for learning and personal practice.
