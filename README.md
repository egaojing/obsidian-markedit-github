# MarkEdit GitHub — Obsidian Theme

An Obsidian port of the **GitHub Light / GitHub Dark** themes that ship with [MarkEdit](https://github.com/MarkEdit-app/MarkEdit), the macOS Markdown editor.

The goal is not "a GitHub-ish look" but a faithful reproduction: every color, border, radius and type ratio comes from MarkEdit's own theme source, cross-checked against pixel samples taken from a live MarkEdit window.

![MarkEdit GitHub in Obsidian](./compare.png)

## What's ported

| Element | MarkEdit behaviour | Ported |
| --- | --- | --- |
| Headings | `accent` color, `bolder` weight, compact scale (`+5 / +3 / +1 px` over body) | H1 1.33em · H2 1.2em · H3 1.07em · H4–H6 1em, weight 700 |
| Body | `#1f2328` on `#ffffff`, 15 px | `#1f2328`, 16 px |
| Inline code | `lighterBackground` fill, 3 px radius | `#f0f1f2`, 3 px radius |
| Code block | white fill, 1 px hairline border, mono font | `#ffffff` + `#d7d7d8`, 6 px radius |
| Blockquote | green text, italic, 3 px green rule | `#2d6130`, italic, 3 px left rule |
| Lists | orange markers (`#953800`) | `#8a3e16` |
| Task list | square checkbox, accent fill, white check | 2 px radius, `#4086f7` |
| Table | hairline grid, no fill, no zebra | `#d2d9df`, 1 px |
| Horizontal rule | 4 px, accent-tinted | `#b2c2e1`, 4 px |
| Links | underlined, dark navy | `#152f65` |

Dark mode maps the same list onto MarkEdit's GitHub Dark palette (`#0d1117` background, `#e6edf3` text, `#79c0ff` headings, `#7ee787` quotes).

## Install

### From the community directory (recommended)

Once the theme is published, open **Settings → Appearance → Manage → Themes → Browse**, search for **MarkEdit GitHub**, and install.

### Manually

Download `theme.css` and `manifest.json` from the [latest release](../../releases/latest) and place both in:

```
<your-vault>/.obsidian/themes/MarkEdit GitHub/
```

Then choose **MarkEdit GitHub** under **Settings → Appearance → Theme**.

## Style Settings

The theme ships three optional toggles for [Style Settings](https://github.com/mgmeyers/obsidian-style-settings). Everything else is fixed to match MarkEdit exactly.

- **引用块样式 / Blockquote style** — MarkEdit's green italic (default), or plain text color without italics.
- **使用 Obsidian 默认大标题 / Use Obsidian heading scale** — turn on to restore Obsidian's larger default heading sizes.
- **表格使用等宽字体 / Monospace tables** — apply `ui-monospace` to the whole table.

These exist because MarkEdit is a single-document writer while Obsidian is a long-term knowledge base: green italics get tiring over long excerpts, compact headings blur outline navigation, and monospaced CJK tables get cramped. The defaults are faithful to MarkEdit except for the table toggle.

## Notes on fidelity

Two values intentionally differ from MarkEdit's source constants, because MarkEdit's on-screen rendering differs from the hex values it declares:

- Headings render as `#214fa8`, not the declared accent `#0550ae` — WebKit color management darkens them.
- Blockquote green renders as `#2d6130`, not the declared `#116329`.

The port follows the rendered result, which is what you actually see in MarkEdit.

## Credits

- Theme design and the GitHub Light / Dark palettes: [MarkEdit](https://github.com/MarkEdit-app/MarkEdit) (MIT).
- This Obsidian port: [@egaojing](https://github.com/egaojing).

## License

MIT — see [LICENSE](./LICENSE).
