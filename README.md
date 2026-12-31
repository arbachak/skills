# Agent skills for writing and coding

Add a skill to your project once so you don’t have to repeat the same instructions in every prompt. Each skill is a folder of instructions and examples in the [Agent Skills](https://agentskills.io/specification) format.

## [Typography](skills/typography/SKILL.md)

In a price like `1 490 ₽`, `typography` makes both spaces nonbreaking so the amount and currency stay together on narrow screens.

The skill also formats quotation marks, dashes, and numbers. It supports [39 languages](skills/typography/SKILL.md#languages) and identifies the language of each passage.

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

The skill formats text people see on a page or hear through a screen reader. This includes button labels in JSX, messages in translation files, and articles published from Markdown.

By default, it only edits text you add or change. It leaves variable names, translation keys, comments, and logs intact.

An agent can select `typography` automatically for a UI task. This Russian example asks for a price and an “Add to cart” button on a product card.

> Добавь в карточку товара цену 2 490 ₽ и кнопку «В корзину».

For plain text, README files, and technical documentation, ask explicitly for a typography check or edit. Here’s a review-only example.

> `$typography Проверь типографику в README.md без изменения файла.`

### Example in Russian

**Before**

```text
Доставка в город - 1 490 ₽.
```

**After (HTML)**

```html
Доставка в&nbsp;город&nbsp;&mdash; 1&nbsp;490&nbsp;₽.
```

`&nbsp;` represents a nonbreaking space and `&mdash;` represents an em dash.

**On the page**

> Доставка в город — 1 490 ₽.

The preposition «в» stays on the same line as «город».

<details>
<summary>The same sentence in HTML, JSX, TSX, JavaScript, and TypeScript</summary>

#### HTML

```html
<p>Доставка в&nbsp;город&nbsp;&mdash; 1&nbsp;490&nbsp;₽.</p>
```

#### JSX

```jsx
const delivery = <p>Доставка в&nbsp;город&nbsp;&mdash; 1&nbsp;490&nbsp;₽.</p>;
```

#### TSX

```tsx
const delivery = <p>Доставка в&nbsp;город&nbsp;&mdash; 1&nbsp;490&nbsp;₽.</p>;
```

#### String constants in JavaScript and TypeScript

```ts
const text = 'Доставка в\u00A0город\u00A0— 1\u00A0490\u00A0₽.';
```

In a string, you can write a nonbreaking space as `\u00A0`. If you write `&nbsp;` in the string, React displays all six characters literally.

</details>

### Dependencies and license

The skill consists of Markdown files and adds no dependencies to your project.

If you distribute the skill with your project, include the full [MIT license](LICENSE) in `licenses/typography.txt`.
