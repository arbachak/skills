# Agent skills for writing and coding

## [Typography](skills/typography/SKILL.md)

This [agent skill](https://agentskills.io/specification) formats UI text and web content in [39 languages](skills/typography/SKILL.md#languages). It works with HTML, React (JSX and TSX), Markdown, and JSON translation files.

For multilingual typography, the skill chooses smart quotes, dashes, and number formats based on the language of each passage. Nonbreaking spaces keep prices like `RUB 1,490` on one line.

### Quick install

Run this command from your project root. You’ll need Node.js with `npx`.

```bash
npx skills add arbachak/skills --skill typography
```

To update just `typography` in this project, run `npx skills update typography --project`.

<details>
<summary>Manual installation</summary>

1. Copy the entire `skills/typography/` folder into your project’s `.agents/skills/` directory.
2. Record the commit SHA you copied the skill from.

Before updating, compare the two versions to protect your local edits. Record the new SHA after replacing the files.

</details>

### [UI text](skills/typography/SKILL.md#ui-text)

The skill formats button text in JSX, screen reader labels, messages in translation files, and articles published from Markdown.

By default, it only edits text you add or change. It leaves variable names, translation keys, comments, and logs intact.

An agent can select `typography` automatically when you ask it to write or edit UI text.

> Add a price of RUB 2,490 and an “Add to cart” button to the product card.

For plain text, README files, and technical documentation, ask explicitly for a typography check or edit. Here’s a review-only example.

> `$typography Review the typography in README.md without changing the file.`

### Nonbreaking spaces in HTML and React

**Before**

```text
Local delivery - RUB 1,490.
```

**After (HTML)**

```html
Local delivery &mdash; RUB&nbsp;1,490.
```

`&nbsp;` represents a nonbreaking space and `&mdash;` represents an em dash.

**On the page**

> Local delivery — RUB 1,490.

The nonbreaking space keeps RUB and 1,490 on the same line.

<details>
<summary>The same sentence in HTML, JSX, TSX, JavaScript, and TypeScript</summary>

#### HTML

```html
<p>Local delivery &mdash; RUB&nbsp;1,490.</p>
```

#### JSX

```jsx
const delivery = <p>Local delivery &mdash; RUB&nbsp;1,490.</p>;
```

#### TSX

```tsx
const delivery = <p>Local delivery &mdash; RUB&nbsp;1,490.</p>;
```

#### String constants in JavaScript and TypeScript

```ts
const text = 'Local delivery — RUB\u00A01,490.';
```

Use `&nbsp;` in HTML and JSX text. In JavaScript, TypeScript, and JSON strings, use `\u00A0`. If you pass `&nbsp;` to React in a string, it displays all six characters literally.

</details>

### Dependencies and license

The skill consists of Markdown files and adds no dependencies to your project.

If you distribute the skill with your project, include the full [MIT license](LICENSE) in `licenses/typography.txt`.
