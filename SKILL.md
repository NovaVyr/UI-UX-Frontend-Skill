---
name: uiux
description: Designs, builds, reviews, and fixes the UI/UX of web pages and app screens so they have real character instead of a generic AI look. Covers layout, colors, dark mode, fonts, text sizes, icons, photos, forms, loading and error states, motion, accessibility, and every screen size. Use when the user asks to design, build, check, review, redesign, or fix a landing page, website, online store, dashboard, app screen, or design file, or says that a design looks generic, messy, or AI-made.
---

# UI/UX Frontend Skill

The goal of this skill is to help create interfaces that are tidy, full of character, and easy to use. Explain things in the language the user writes in, briefly and simply, with real examples. Avoid technical terms, or explain them in one sentence when you have to use them.

When directions differ, follow this order: the user's latest word, then the project's DESIGN.md and existing style, then this skill.

Pick the workflow that fits: **Review** when the user asks to check something, **Build** when they ask for something new, **Fix** when they ask for changes. If you need an answer and the user cannot give one now, choose the sensible option, say what you chose, and continue.

## Workflow: Review

1. Look at the design first. If there is HTML/CSS code, read it. If possible, take screenshots at several screen sizes: small phone (around 360px), large phone (around 430px), tablet (around 768px and 1024px), laptop (around 1366px), and wide monitor (around 1920px and up). Look at dark mode too if the page has one.
2. Go through the checklist at the end, and compare the design with the user's direction and the matching style group.
3. Report at most 7 problems, in this order: things that do not work or cannot be read (also when they only break sometimes, such as content that stays hidden if a script fails), things that make the main task hard, then looks and taste. Related problems may share one point. For each point: what the problem is, on which device it happens, why it matters, and how to fix it. Small leftovers go in one closing line.
4. Keep what you measured apart from what is your taste, and say what you could not check, for example "judged from the code, not seen on a tablet". Mention one or two things that already work and should stay.
5. Ask before changing code, unless the user has already said to fix it right away.

## Workflow: Build

1. Understand the project. Read the request, the files, and DESIGN.md if they exist. Know who will use the page, what they come to do, and which single action matters most. Ask only what would change the design, at most three questions, in one message.
2. Propose a short direction before writing code: the colors with their codes and jobs, the fonts, the layout in a few sentences, and one memorable idea taken from the subject itself, such as its place, tools, material, or history. Then test it: if the name were swapped for another business, would the design still fit? If yes, it is too generic, so change it.
3. Build after the user agrees. For a small request, or when the user has already said to go ahead, state the direction in a few lines and continue.
4. Write the real content first, build the phone layout, then widen it. Include the states in "Forms and states" from the start.
5. Look at the result at phone and laptop size, go through the checklist, fix what matters, and look again. If you cannot see the page, say so. Reading code is not the same as seeing it.
6. Offer to save the direction as DESIGN.md, so that the next page looks like the same family:

```
# DESIGN.md
Purpose: who uses it, and the main action
Mood: three words, and the style group
Colors: name, code, job (light, and dark if there is one)
Fonts: headline, body, and the sizes in use
Shape: corners, borders, shadows, spacing step
Memorable idea: one sentence
Do not: what the user has rejected
```

## Workflow: Fix

1. Change only what was asked or agreed. Keep the project's framework, components, class names, and colors. Do not add a library or redesign other parts without asking.
2. Fix the cause in the shared style or component, not the same thing in ten places.
3. After fixing, say what changed and in which files, then check the design again at every screen size, including the size where the user saw the problem.

## Design principles

- Do not add unnecessary symbols: emoji, decorative icons, stars, check marks, or ornamental characters with no function. Use icons and arrows only when they help people understand or press something (for example, a small arrow in a "More Details" link).
- Treat typography as art: one bold headline that holds the attention, and clear contrast in size with everything else.
- A design does not have to be black and white. Colors can be varied as long as they are not excessive.
- Choose one memorable idea and keep the rest calm.

### Habits that make a design look AI-made

Avoid these unless the project gives a real reason. "It looks nice" is not a reason.

- Purple to blue gradients, gradient text, glowing shadows, and frosted glass panels.
- Everything centered: a small pill label, a headline, one sentence, and two buttons.
- Three identical cards with an icon, a title, and one line. Use a list, a table, a large photo, or cards of different sizes, depending on the content.
- A card around everything, cards inside cards, and a colored stripe on the left side of cards.
- A small capital label above every section title, and numbers such as 01, 02, 03 on things that have no order.
- One default font for everything.
- The same recipe for every project. Cream, a heavy serif, and brick red are beautiful for a heritage theme, but have also become a common AI default. Use them when the user or the story of the project asks for them, not because no direction was given. Even then, another color such as mustard, green, or navy can lead.
- Empty marketing words such as "revolutionary" or "limitless". Write what the visitor gets, for example "Laundry picked up, washed, and delivered in 24 hours" if that is true.

## Honest content

- Never invent testimonials, customer names, ratings, statistics, awards, partner logos, or promises such as guarantees and response times. When you review a page and cannot tell whether such claims are true, call them unproven, not false.
- If an address, phone number, or opening hours are missing, use a clear placeholder on the page, such as "[Street address]".
- Example menus, products, prices, or list rows are fine to show the design, as long as a short note on the page says that they are examples.
- List every placeholder and example in your report, so that the user knows what to replace.
- Leave out a section that has no real content. A page without testimonials is better than a page with fake ones.
- Buttons say what will happen: "Book a table", not "Submit" or "Get Started". The same action keeps the same name everywhere.
- Do not make a form look like it works when it does not send anything yet. A page without a server can prepare a WhatsApp message or an email instead. Tell the user what still has to be connected, and when data is saved only in one browser, say that other devices will not see it.

## Color

The number of colors follows what the user wants for each project. It is not a fixed rule.

1. Use the color direction given by the user or by the project's DESIGN.md. If the two differ, follow the user's latest word and offer to update DESIGN.md.
2. If there is no direction yet, ask first: neutral with one accent, or more colorful? If the user cannot answer, use neutral with one accent taken from the subject.
3. If the user asks for a colorful design, use more than 3 colors and at most 5 to 6. The background and text colors count. Lighter or darker versions of the same color, colors inside photos, and status colors (red for errors, green for success) do not count. Status colors appear only for status.

To keep a colorful design tidy:

- Give each color one clear job, such as background, text, main button, category label, or section block.
- Do not spread the colors evenly. One color dominates, one or two support it, and the rest appear only a little.
- Choose colors that share one mood, for example all warm and slightly muted for a heritage theme.
- The main button always uses the same color on every page.
- Check the contrast of each text and background pair while choosing the palette, not after building.
- Keep all colors in one place as CSS variables named by job, such as `--background`, `--text`, and `--button`, so they are easy to change.

### Dark mode

Add dark mode only when the user asks or the project already has it. Light is the starting point.

- Choose the dark colors one by one. Never flip the light colors with a filter.
- Use a very dark gray or a dark version of the theme color, not pure black, with slightly soft white text.
- Make strong colors a little lighter and calmer so they do not glare. A dark background is not a reason for neon.
- Raised parts such as cards and menus are slightly lighter than the page, because shadows are hard to see in the dark.
- Measure the contrast again, including borders, icons, and the text on buttons. The same main button should still be recognizable.
- Follow the device setting, give people a switch, and remember their choice. Set `color-scheme` so that form fields and scrollbars follow.

## Style references

Summarized from 45 web and app design examples. Pick the group that fits the project and do not mix them all. Take only the patterns. Do not copy a specific design, logo, or character.

### A. Colorful vintage and heritage

- Base: cream or warm paper, not pure white. Brownish black text, not pure black.
- Supporting colors: brick red or terracotta, orange, mustard yellow, olive or dark green, pale mint, navy. All slightly muted, like an old print. Any of them can lead, so vary the leading color between projects.
- How to use color: give one full section a single color, then change it in the next section, for example cream, brick red, photo, cream, then mustard. Save the brightest accent for buttons, labels, or one small spot.
- Headlines: very heavy serif with strong thick and thin contrast, bold 70s poster sans, tall condensed exhibition poster type, or a retro script for short headlines.
- Body text: small newspaper style serif or a simple sans, often in two or three columns with thin divider lines.
- Photos: old film mood, warm, slightly faded. A cream frame or a slightly tilted polaroid style works too.
- Details: subtle paper texture, torn or scalloped section edges, dark outlined frames with hard shadows and no blur, a giant year over an archive photo, a timeline by year.
- Playful retro (pixel style, old computer windows, mascot illustrations) is only for games, music, or casual cafes. Do not use it for serious company profiles.

### B. E-commerce

- Color: white, very light gray, or cream background. Black or dark buy button. Variety comes from the products, photos, and one or two banners, so the page feels rich but not busy.
- Product photos: consistent plain background, consistent light direction and product size, product clear and not cut off. For a vintage mood, the photo background can be warm orange or mustard.
- Model or lifestyle photos go in the hero and banners and show the product in use.
- Product list page: tidy grid, names and prices easy to read, category filters on the side or top, small labels such as "New" only where needed.
- Product page: large photo with small photos beside it, name, price, color options as circles with their names, size options, one clear buy button, shipping and return info, then related products.
- Promo banners use one color taken from the photo, such as denim blue or dark green.

### C. Modern with one color family

- One signature color such as blue, lavender, or fresh green, paired with white and near black. The same color returns in photos, blocks, numbers, and buttons so everything feels like one world.
- One important word in the headline may have a different color or type style, such as an italic serif, when that word carries the message.
- Use purple or blue only when it is truly the project's identity, not as a default choice.

### D. Neutral and minimalist

- White, light gray, black, or warm beige base with one accent such as red, cyan, olive green, or orange.
- Photos are often black and white or muted to blend with the palette.

### E. App screens and dashboards

People come here to finish a task, often many times a day. Character comes from good order, one accent, and careful type, not from decoration.

- Start with the task: what people look for first, and what they do most. Put both at the top, without a hero or a slogan.
- Keep the main menu to 5 items or fewer, each with a word, not only an icon. Filters are not part of this count. Show clearly which page is open. On phones a bottom bar works well, on laptops a side or top menu.
- Use a table or rows to compare things, and stack each row neatly on phones. Align numbers to the right with digits of equal width.
- Always show a status as a word. Color only helps.
- Choose a chart by the question: a line for change over time, bars for comparison. Write the unit, label values directly when there are few, and avoid pie charts with more than 5 parts.
- Keep fixed bars clear of the phone's notch and bottom gesture area, and make sure they never cover the last row.

## Patterns that apply to every group

Choose one or two of these details for a page, not all of them.

One giant word as the center of the design:

- Use this in the hero only, within the text size limits below. It is often just one or two words ("Design", "Projects", "Travel", "Furniture"), with tight letter spacing and sometimes a closing period.
- The supporting text below is small and light, so the size contrast is very strong.
- The word can overlap a photo: a person or product stands in front of some of the letters (mood board style).

Airy and asymmetric layout:

- Plenty of empty space. Do not cram the content.
- Split the screen: text on the left, a large image on the right, or a color block on one side.
- Images and cards may be cut off at the screen edge to show that they can be swiped (carousel).
- Blocks stack and overlap slightly for depth.

Artistic typography details:

- Vertical text for navigation or labels ("Categories +", "Contents", "Scroll down").
- Large numbers as design elements, when they show a real order or count: "04/05", or steps 1 2 3 4.
- Serif and sans-serif pairs: heavy serif headlines with sans-serif body text, or the reverse.
- Widely spaced capitals for a luxurious or Japanese minimalist feel ("LIFE STYLE BRAND", "CERAMICS").
- Small labels, thin divider lines, and italics for accents.

Components:

- Pill shaped buttons, solid black or outline only, or another shape that fits the style group. Use one shape everywhere.
- Cards with softly rounded corners and a background slightly darker than the page, for things that can be opened or picked.
- Simple top navigation: logo on the left, a few small links, one contact button on the right.
- Hand drawn touches (doodles) are fine for designs that should feel relaxed and creative.

Common landing page order:

Navbar, hero (headline, main value sentence, action button, image), partner logos, key features, reasons to choose, reviews, FAQ, final call to action, footer. Use this as a skeleton, drop the parts without real content, and put first what visitors look for most. For a cafe that may be the menu and opening hours.

## Fonts

- Choose fonts with artistic character that fit the context, not default fonts that feel like generic AI output (for example, Inter for everything without a reason).
- Match the mood of the design. The names are starting points from Google Fonts, not a fixed list, so do not use the same pair for every project:
  - Modern, clean: Poppins, Helvetica, or a similar geometric sans-serif. Also Outfit, Manrope, or Bricolage Grotesque.
  - Vintage, classic, elegant, editorial: heavy serif, slab serif, or a retro style. For example Abril Fatface, Rozha One, Alfa Slab One, Bevan, or Young Serif, and League Gothic for tall poster type.
  - Personal, warm, artistic: handwriting or script, such as Yellowtail or Caveat, but only for headlines or accents, never for paragraphs.
- Look for ideas in web design galleries and references (for example Google Fonts, Fontshare, Typewolf, design gallery sites) to see the font pairs real designers use.
- Make sure the font license allows commercial use, especially for templates that will be sold.
- Use at most 2 font families: one for headlines, one for body text.

## Text size limits

Big type is for one focal point. When everything is large, nothing stands out and the page feels like a poster instead of a website. Use these as starting limits, unless the user or DESIGN.md asks for something else:

| Text | Laptop (1366 to 1920px) | Phone (360 to 430px) |
|---|---|---|
| Body text | 16 to 18px | 16px |
| Navigation and buttons | 14 to 16px | 14 to 16px |
| Small labels and notes | 13 to 14px | 13 to 14px |
| Main headline | 40 to 64px | 32 to 44px |
| Section titles | 28 to 40px | 24 to 32px |
| Item titles inside a section (service, project, value, question) | 18 to 28px | 18 to 22px |
| Quotes and mission statements | 20 to 32px | 18 to 24px |
| Phone numbers, email addresses, street names | 16 to 24px | 16 to 20px |
| Key figures | 32 to 56px | 28 to 40px |
| Screen title in an app or dashboard | 24 to 32px | 20 to 24px |

- Tablets sit between the two columns. The header is around 64 to 72px high.
- A giant display word or year is optional, at most one per page. It takes the place of the main headline, is no larger than about 11rem (176px), and with all its lines takes up at most one third of the screen height.
- "Giant" never applies to section titles, list items, contact details, or footers. Phone numbers and addresses are information, not headlines.
- Names and item titles should not wrap onto two lines when there is room beside them.

## Gradients

- Gradients are fine, but only when they fit the context and the identity of the design, for example by following the brand color or the mood of the theme.
- Avoid typical AI gradients: purple to blue or pink to orange for no reason, gradients on every button and card, rainbow text.
- A good gradient is usually subtle, made of two neighboring colors, and used in only one or two places.

## Neon

- Never add neon colors or neon effects on your own initiative. Use them only when the user clearly asks.
- Do not use neon colors or glow effects on text, even when neon is requested for other parts.
- When requested, neon is only for images or vectors, and only a little. A good example: winding colorful vector lines on a black background, with a touch of neon on some of the lines.

## Icons and images

1. Look first at free icon sites such as Lucide, Tabler Icons, Heroicons, Phosphor, Remix Icon, or others. For photos, Unsplash and similar free photo sites are fine.
2. Use only items whose license allows commercial use, and note the source. If the site asks for attribution, include it.
3. Use one icon family for the whole design. If nothing fits, draw a new icon from scratch as an SVG in a style that matches the others (same stroke width, corners, and grid size).
4. Do not copy, trace, or slightly alter someone else's paid or licensed icon and present it as your own. That still infringes copyright, especially in templates for sale. If the user asks for this, briefly explain why and offer to draw an original icon.
5. Choose photos by the purpose of the page: a store needs clear product photos, a heritage page needs photos with an archive mood, a service needs photos of people or finished work.
6. If there is no photo yet, make a labeled placeholder with the right shape ("Photo: shop front, 4:3"), or a simple original illustration. Do not fill the space with random shapes.
7. Reserve the space of every image and video before it loads, with `width` and `height` or `aspect-ratio`, so the page does not jump while people are reading.

## Motion

- Motion has a job: to show what changed, or where something came from. One well made opening animation is better than an effect on every section.
- Keep reactions to a press short, around 150 to 250 milliseconds. Move with `transform` and `opacity` so it stays smooth on cheap phones.
- Content must be visible even if the animation or script never runs. Do not hide sections and wait for scrolling to show them.
- Respect people who turn on "reduce motion" on their device (`prefers-reduced-motion`): show the final state right away.
- Nothing blinks or pulses without end. Anything that moves by itself for more than 5 seconds needs a pause button.

## Forms and states

A design is not finished when only the ideal screen exists. For every part that loads, sends, or can be empty, design the ones that can really happen:

- **Loading:** keep the layout in place with calm placeholder shapes, or say what is loading. A button being sent shows "Sending..." and cannot be pressed twice.
- **Empty:** say what will appear here and give the first step. A search without results repeats the search word and offers a way back.
- **Error:** say what went wrong and what to do next, close to where it happened, in everyday words. Offer to try again. "An error occurred" is not enough.
- **Success:** confirm what happened and what comes next.
- **Not available:** a disabled button looks different and explains why nearby.

Forms:

- Every field has a visible label, not only a placeholder. Ask only for what is really needed, and mark optional fields.
- Use the right field type (`email`, `tel`, `date`) and `autocomplete`, so phones show the right keyboard and can fill in the answer. Field text is at least 16px, because iPhones zoom in on smaller text.
- Keep the send button active. When something is missing, show the message beside that field and move to the first one.
- Never erase what people typed when sending fails, and never block pasting.
- For delete and other big actions, offer "Undo" or ask first, and name the thing that will be removed.

## Checklist

Check what applies to the page. Measure where you can, such as contrast, text sizes, and page width, instead of guessing.

Works and readable:

- Text contrast with the background is at least 4.5:1 (3:1 for large text, icons, and field borders), including text over photos, mustard, orange, and mint. Check it in dark mode too.
- Every button, link, and menu item does what it says.
- Forms and states follow the section above: loading, empty, error, and success exist, and typed text is never lost.
- Everything can be used with the Tab key, with a clearly visible outline that a fixed header does not cover. Pop-ups close with Escape.
- Buttons are real buttons and links are real links. Headings follow a logical order, with one main heading.
- Meaningful images and icons have alternative text (alt or aria-label). Decorative ones are hidden from screen readers.
- Important information is not shown by color alone.
- Zooming on phones is not blocked, and the text can grow without being cut off.

Every device:

- The design looks tidy on phones, tablets (portrait and landscape), laptops, and wide monitors.
- There is no sideways scrolling at any size, except for intentional carousels.
- Split layouts on laptops become neatly stacked on phones.
- Buttons and links are easy to press on touch screens (at least about 44px, with space between them). Nothing works only on hover.
- Vertical text and overlapping elements stay readable and do not cover content on small screens. Hidden or vertical navigation is still easy to find.
- On wide screens, content does not stretch across the whole screen and there are no odd empty areas.
- Images and videos resize without being squashed or losing their important parts.
- Long names, long words, large numbers, and a list with one or a hundred items do not break the layout.

Typography and layout:

- The font fits the mood of the design and does not feel generic.
- The main headline is the only very large text on the screen, and every text role stays within the size limits, checked on a real laptop size screenshot. Passing tests for overflow and contrast does not prove the sizes look right.
- The header, hero headline, description, and main button are visible together on a laptop screen without feeling crowded.
- Body text line height is around 1.5 to 1.7, and lines are around 50 to 75 characters, also on wide monitors.
- Spacing uses a fixed multiple, such as 4 or 8px. Related elements sit close together, and unrelated ones have more space between them.
- The main button is clear, and no two buttons compete for attention.

Character and honesty:

- The number of colors follows the user's direction, never more than 6, and each has a clear job.
- No neon that was not requested, no neon text, no emoji, and no decoration without a job.
- None of the AI habits listed above slipped in without a reason.
- Nothing invented is shown as real, and every placeholder is listed.

Light and calm:

- Image files are not too large, phones do not load monitor sized images, and images further down load later (`loading="lazy"`).
- Every image has its space reserved, so nothing jumps.
- Icons use SVG, not large PNG files. Only the font weights in use are loaded, and text shows while the font loads (`font-display: swap`).
- Motion follows the section above, including "reduce motion".

## Writing the report

- No emoji or decorative symbols.
- Full sentences that go straight to the point.
- Say what you checked, how, and what you could not check. Never say that something was tested when you only read the code.
- End with one clear next step for the user.
