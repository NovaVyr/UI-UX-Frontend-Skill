# UI/UX Frontend Skill

A Claude skill for designing, building, and reviewing web pages and app screens with real character, instead of the generic look most AI output has.

AI often falls back on the same design: purple gradients, three identical cards, emoji everywhere, one default font, and testimonials from people who do not exist. This skill gives it clear rules to avoid that, and to finish the parts that are often forgotten, such as error messages and dark mode.

It is one text file. There is nothing to run and no other software to install.

## What it does

- **Reviews a page.** You get up to 7 problems, the most serious first, each with the reason and the fix. Claude asks before it changes your code.
- **Builds a new page.** Claude first proposes colors, fonts, and one memorable idea taken from your subject, then builds after you agree.
- **Fixes an existing page.** Claude changes only what you asked for and keeps your framework and components.

## What it covers

- Color, from neutral with one accent to colorful palettes of up to 6 colors, and dark mode
- Fonts that fit the mood, with size limits for phones and laptops so that text does not become too big
- Style directions: vintage and heritage, e-commerce, modern, minimalist, and app screens
- Icons, photos, gradients, neon, and motion, including people who turn motion off
- Forms, and what the page shows while loading, when empty, and when something fails
- Honest content: missing facts become clear placeholders, not invented reviews or numbers
- A checklist for phones, tablets, laptops, and wide monitors

## How to install

**Claude app**

1. Download `SKILL.md` and put it in a folder named `uiux`.
2. Zip the folder.
3. Upload the zip in the skills section of your settings.

**Claude Code**

Put the file at `~/.claude/skills/uiux/SKILL.md`. On Windows that is `.claude\skills\uiux\SKILL.md` inside your user folder. For one project only, use the `.claude/skills/uiux` folder inside that project.

To update, replace the file with the new one.

## How to use

Ask in your own language. For example:

- "Check the UI/UX of this page."
- "Design a colorful vintage landing page for a coffee shop, 5 colors."
- "Build a dashboard for my repair shop, with dark mode."
- "The text on my website is too big. Fix it."

To make sure that the skill is used, mention it by name: "use the uiux skill". In Claude Code you can also type `/uiux`.

You get the best result when you say who the page is for, what visitors should do there, and which style or colors you like. A screenshot or the HTML file helps a lot for a review.

## What it cannot do

- It guides Claude. It does not check your page automatically, and results differ from one request to the next.
- Claude can only judge what it can see. If it cannot open your page in a browser, it should say so, and you should look at the result on your own phone and laptop.
- It does not include color palettes, icons, or fonts to download.
- Use it instead of, not together with, another design skill, because their style advice can conflict.

## Sources and thanks

The style rules come from 45 web and app design examples. The text is written for this skill. Some ideas for the technical checks came from these projects and standards:

- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder
- [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) by Vercel
- [WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) by the W3C
- The frontend-design skill by Anthropic, and the skills ui-design by uizze, better-ui by Jakub Krehel, improve-animations by Emil Kowalski, improve-ui by ibelick, design-lab by 0xdesign, and senior-frontend by claude-code-templates

## Contributing

Suggestions are welcome. Open an issue, describe what you would add or change, and attach a screenshot if you can.

## License

MIT. See the LICENSE file.
