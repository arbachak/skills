---
name: typography
description: Use when writing or editing UI text and web content, including screen reader labels. Apply language-specific rules for spacing, quotation marks, dashes, and numbers across 39 languages. For plain text, README files, and technical documentation, use only when explicitly asked to review or fix typography.
license: MIT
---

# Typography

Edit typography only. Preserve the wording, meaning, numerical values, and document structure. If the user asks for a review only, point out the affected passages and suggest corrections without changing any files.

## UI text

Format text people see on a page or hear through a screen reader. By default, work only on passages you create or change as part of the task. Check where a string is used to determine its purpose.

- In HTML, JSX, and TSX, format headings, labels, button text, hints, messages, and text values in `alt`, `title`, `placeholder`, and `aria-label`. Preserve IDs and references to them in `aria-labelledby` and `aria-describedby`.
- In constants, expressions, and translation files (JavaScript, TypeScript, JSON), edit only user-facing text. Preserve keys, variable names, and placeholders such as `{count}` and `${city}`.
- In Markdown and MDX, format articles and other content used to build web pages. Apply the JSX rules to JSX markup inside MDX.
- For plain text, README files, and technical documentation, act only on an explicit request to review or fix typography. Review or edit an entire file or project only when the user requests that scope.
- Skip comments, logs, debug messages, and commit messages. Leave a string unchanged if its purpose is unclear or it also serves as a technical value.

For example, in `<button aria-describedby="cart-hint">В&nbsp;корзину</button>`, the space in the label changes while the ID `cart-hint` stays intact.

## General rules

### Identify the language

1. Identify the language of each passage from its words and the surrounding text. In multilingual text, consider standalone quotations, sentences, and labels separately. Do not infer the language of an entire phrase from a single name, brand, or abbreviation.
2. Before reviewing or editing, use the table below to read only the relevant language files. Read each file once. Leave a passage unchanged if you cannot identify the language, it is missing from the table, or its reference file is unavailable. In a review, note what you skipped.
3. Apply each language’s rules only to the corresponding passage. Choose outer quotation marks according to the surrounding sentence. Do not translate the text. Preserve the script, capitalization, diacritics, and order of given and family names. Keep the rules for short words specific to each language.

For example, `В парке. Read the "Guide" first.` → `В парке. Read the “Guide” first.`

### Languages

| Language | Rules |
| --- | --- |
| Albanian | [sq.md](references/sq.md) |
| Belarusian | [be.md](references/be.md) |
| Bulgarian | [bg.md](references/bg.md) |
| Catalan | [ca.md](references/ca.md) |
| Chinese | [zh.md](references/zh.md) |
| Croatian | [hr.md](references/hr.md) |
| Czech | [cs.md](references/cs.md) |
| Danish | [da.md](references/da.md) |
| Dutch | [nl.md](references/nl.md) |
| English | [en.md](references/en.md) |
| Esperanto | [eo.md](references/eo.md) |
| Estonian | [et.md](references/et.md) |
| Finnish | [fi.md](references/fi.md) |
| French | [fr.md](references/fr.md) |
| German | [de.md](references/de.md) |
| Greek | [el.md](references/el.md) |
| Hungarian | [hu.md](references/hu.md) |
| Indonesian | [id.md](references/id.md) |
| Irish | [ga.md](references/ga.md) |
| Italian | [it.md](references/it.md) |
| Kazakh | [kk.md](references/kk.md) |
| Korean | [ko.md](references/ko.md) |
| Kyrgyz | [ky.md](references/ky.md) |
| Latvian | [lv.md](references/lv.md) |
| Lithuanian | [lt.md](references/lt.md) |
| Norwegian | [no.md](references/no.md) |
| Ossetian | [os.md](references/os.md) |
| Polish | [pl.md](references/pl.md) |
| Portuguese | [pt.md](references/pt.md) |
| Romanian | [ro.md](references/ro.md) |
| Russian | [ru.md](references/ru.md) |
| Slovak | [sk.md](references/sk.md) |
| Slovenian | [sl.md](references/sl.md) |
| Spanish | [es.md](references/es.md) |
| Swedish | [sv.md](references/sv.md) |
| Tajik | [tg.md](references/tg.md) |
| Thai | [th.md](references/th.md) |
| Turkish | [tr.md](references/tr.md) |
| Ukrainian | [uk.md](references/uk.md) |

### Punctuation and numbers

- Preserve a consistent regional or editorial style if it is valid for the language. For new text or straight quotes with no established style, use the defaults in the language reference. The quotation mark and number examples are based on Unicode CLDR 49.1.
- Identify the role of each symbol. Distinguish apostrophes, quotation marks, unit symbols, and string delimiters in code. Check whether a dash-like character is a hyphen within a word, a range separator, a dash within a sentence, or a minus sign.
- Number examples illustrate local conventions. Preserve date order, currency, precision, leading zeros, and separators in existing data. If a value is ambiguous, keep the original notation.
- Keep only short groups of related words or symbols together. Preserve whitespace that affects markup. Avoid inserting spaces between words in writing systems that do not use them.

### Editing boundaries

- Preserve addresses, paths, brand spelling, identifiers, product codes, version numbers, and commands. If a symbol’s role is unclear, leave it unchanged and flag the ambiguity. For example, `12-04` could be an order number.
- In Markdown and MDX, preserve link destinations, list syntax, indentation, and significant trailing spaces. Skip inline code, code blocks, and metadata fields. When heading IDs are generated from text, preserve each heading’s existing ID.
- When editing the visible text of a reference link, keep its original label and definition. For shortcut and collapsed links, make the label explicit if the text changes. Given `[the "Guide"]: /guide`, change `[the "Guide"]` or `[the "Guide"][]` to `[the “Guide”][the "Guide"]`. Verify that the link still points to the same destination.
- In HTML, JSX, and TSX, preserve tag structure, classes, and technical attributes. Skip the contents of `pre`, `code`, `script`, `style`, `samp`, and `var`.
- Do not run a global replacement across the file. Preserve code logic, formulas, and the quotes that delimit strings and attribute values.

### How to write nonbreaking spaces

In the language examples, `⍽` represents a nonbreaking space (U+00A0) and `\u202F` represents a narrow nonbreaking space (U+202F). Use the notation appropriate to the source format.

| Context | How to write a nonbreaking space |
| --- | --- |
| Plain text, Markdown, and MDX paragraphs | Insert U+00A0 directly, as in `в городе`. |
| HTML | Use `в&nbsp;городе` by default. If the document uses `в&#160;городе` or a literal U+00A0, follow that convention. |
| JavaScript, TypeScript, and JSON strings | Use `"в\u00A0городе"` or a string containing a literal U+00A0. |

For a narrow nonbreaking space, use U+202F directly in text, `&#8239;` in markup, or `\u202F` in a JavaScript, TypeScript, or JSON string. Preserve correctly placed nonbreaking spaces. Do not turn `&nbsp;` into `&amp;nbsp;`. A second pass should leave correctly formatted text unchanged.

### Check the edited passages

1. Check identical labels in context. Swedish `Välj ”Nyheter” i menyn.` and Norwegian `Velg «Nyheter» i menyen.` use different quotes. Leave `"Nyheter"` unchanged if the language is unclear.
2. Check independent paragraphs and UI strings separately. A quote in one should never close in another. Finnish `klo 15` keeps its nonbreaking space even when another paragraph follows. A soft line break stays within the same paragraph.
3. Check language-specific boundaries. Keep Korean particles attached (`“부산”에서`) and Chinese punctuation tight against the text (`请选择“消息”。`). Preserve existing Thai line break opportunities (U+200B).
4. Compare URLs, numeric dates, and technical identifiers with the original. Keep query strings, fragments, and hyphens intact, as in `/news?range=7--9#part-2`, `2027-05-04`, and `SKU-12-04`.

## JSX and TSX

Apply the general rules to the text. Choose the notation for each fragment based on its context. A constant can hold a JSX element or a plain string.

### Text between tags and quoted attribute values

In JSX markup, `&nbsp;` produces a nonbreaking space. This also works when the element is assigned to a constant.

```tsx
const element = <p title="в&nbsp;городе">в&nbsp;городе</p>;
```

### String constants and expressions in braces

Use `\u00A0` or a literal nonbreaking space in a string, an object’s string property, or an ordinary template literal. Pass the resulting string in braces. In `{online ? 'в\u00A0сети' : 'нет связи'}`, edit only the labels and preserve the condition.

```tsx
const label = 'в\u00A0городе';
const paragraph = <p title={label}>{label}</p>;
```

| Mistake | What the reader sees | Fix |
| --- | --- | --- |
| `const label = 'в&nbsp;городе';` rendered as `{label}` | `в&nbsp;городе` | `const label = 'в\u00A0городе';` |
| `<p>в\u00A0городе</p>` | `в\u00A0городе` | `<p>в&nbsp;городе</p>` |
| `<p>{'в&nbsp;городе'}</p>` | `в&nbsp;городе` | `<p>{'в\u00A0городе'}</p>` |

### Dynamic values

Add a space next to a placeholder only if the language requires one in the rendered phrase. Insert any missing space in the adjacent text fragment and preserve component boundaries.

```tsx
const delivery = <p>Доставка в&nbsp;{city}</p>;
const caption = `Доставка в\u00A0${city}`;
```

Use `<p>{angle}°</p>` and `<p>@{name}</p>` without a space. In `<p>{name}, спасибо!</p>`, the comma immediately follows the name.

Preserve numerical values in monetary amounts. If the formatter already supplies a space or currency symbol, avoid adding it again. Do not introduce HTML parsing to display a plain string.

### Check the rendered UI

1. Compare the rendered text with the original. Check labels, attribute values, and interpolated values. Make sure `&nbsp;`, `&#8239;`, `\u00A0`, `\u202F`, and the example marker `⍽` do not appear literally in the UI.
2. Check line breaks in narrow and wide columns. If the text does not fit, allow breaks where keeping words together is optional. Do not force an entire paragraph onto one line with `nowrap` or hard-code line breaks with `<br>`.
