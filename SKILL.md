---
name: uiux
description: Use when the user asks to check, review, design, or fix the UI/UX, layout, colors, icons, fonts, or typography of a web page, app screen, or design file.
---

CHECK AND IMPROVE UI/UX

The goal of this skill is to help create interfaces that are tidy, full of character, and free of the generic AI look. Explain things in the language the user writes in, briefly and simply, with real examples. Avoid technical terms, or explain them in one sentence when you have to use them.

DESIGN PRINCIPLES

- Avoid designs that look like generic AI output: random purple to blue gradients, rows of identical cards, empty marketing words.
- Do not add unnecessary symbols: emoji, decorative icons, stars, check marks, or ornamental characters with no function. Use icons and arrows only when they help people understand or press something (for example, a small arrow in a "More Details" link).
- Treat typography as art: bold large letters, clear contrast in size, and a headline that holds the attention.
- A design does not have to be black and white. Colors can be varied as long as they are not excessive.

COLOR

The number of colors follows what the user wants for each project. It is not a fixed rule.
1. Use the color direction given by the user or by the project's DESIGN.md. If the two differ, follow the user's latest word and offer to update DESIGN.md.
2. If there is no direction yet, ask first: neutral with one accent, or more colorful?
3. If the user asks for a colorful design, use more than 3 colors and at most 5 to 6. The background and text colors count. Lighter or darker versions of the same color, and colors inside photos, do not count.

To keep a colorful design tidy:
- Give each color one clear job, such as background, text, main button, category label, or section block.
- Do not spread the colors evenly. One color dominates, one or two support it, and the rest appear only a little.
- Choose colors that share one mood, for example all warm and slightly muted for a heritage theme.
- The main button always uses the same color on every page.
- Keep all colors in one place as CSS variables so they are easy to change.

STYLE REFERENCES

Summarized from 45 web and app design examples. Pick the group that fits the project and do not mix them all. Take only the patterns. Do not copy a specific design, logo, or character.

A. Colorful vintage and heritage:

- Base: cream or warm paper, not pure white. Brownish black text, not pure black.
- Supporting colors: brick red or terracotta, orange, mustard yellow, olive or dark green, pale mint, navy. All slightly muted, like an old print.
- How to use color: give one full section a single color, then change it in the next section, for example cream, brick red, photo, cream, then mustard. Save the brightest accent for buttons, labels, or one small spot.
- Headlines: very heavy serif with strong thick and thin contrast, bold 70s poster sans, tall condensed exhibition poster type, or a retro script for short headlines.
- Body text: small newspaper style serif or a simple sans, often in two or three columns with thin divider lines.
- Photos: old film mood, warm, slightly faded. A cream frame or a slightly tilted polaroid style works too.
- Details: subtle paper texture, torn or scalloped section edges, dark outlined frames with hard shadows and no blur, giant years over archive photos, a timeline by year.
- Playful retro (pixel style, old computer windows, mascot illustrations) is only for games, music, or casual cafes. Do not use it for serious company profiles.

B. E-commerce:

- Color: white, very light gray, or cream background. Black or dark buy button. Variety comes from the products, photos, and one or two banners, so the page feels rich but not busy.
- Product photos: consistent plain background, consistent light direction and product size, product clear and not cut off. For a vintage mood, the photo background can be warm orange or mustard.
- Model or lifestyle photos go in the hero and banners and show the product in use.
- Product list page: tidy grid, names and prices easy to read, category filters on the side or top, small labels such as "New" only where needed.
- Product page: large photo with small photos beside it, name, price, color options as circles, size options, one clear buy button, shipping and return info, then related products.
- Promo banners use one color taken from the photo, such as denim blue or dark green.

C. Modern with one color family:

- One signature color such as blue, lavender, or fresh green, paired with white and near black. The same color returns in photos, blocks, numbers, and buttons so everything feels like one world.
- One important word in the headline may have a different color or type style, such as an italic serif.
- Use purple or blue only when it is truly the project's identity, not as a default choice.

D. Neutral and minimalist:

- White, light gray, black, or warm beige base with one accent such as red, cyan, olive green, or orange.
- Photos are often black and white or muted to blend with the palette.

PATTERNS THAT APPLY TO EVERY GROUP

Giant headline as the center of the design:

- Use this in the hero only, within the type size limits below. The hero is often just one or two very large words ("Design", "Projects", "Travel", "Furniture"), with tight letter spacing and sometimes a closing period.
- The supporting text below is small and light, so the size contrast is very strong.
- The headline can overlap a photo: a person or product stands in front of some of the letters (mood board style).

Airy and asymmetric layout:

- Plenty of empty space. Do not cram the content.
- Split the screen: text on the left, a large image on the right, or a color block on one side.
- Images and cards may be cut off at the screen edge to show that they can be swiped (carousel).
- Blocks stack and overlap slightly for depth.

Artistic typography details:

- Vertical text for navigation or labels ("Categories +", "Contents", "Scroll down").
- Large numbers as design elements: "04/05", "01/Branding", a row of 1 2 3 4.
- Serif and sans-serif pairs: heavy serif headlines with sans-serif body text, or the reverse.
- Widely spaced capitals for a luxurious or Japanese minimalist feel ("LIFE STYLE BRAND", "CERAMICS").
- Small labels, thin divider lines, and italics for accents.

Components:

- Pill shaped buttons, solid black or outline only.
- Cards with softly rounded corners and a background slightly darker than the page.
- Simple top navigation: logo on the left, a few small links, one contact button on the right.
- Hand drawn touches (doodles) are fine for designs that should feel relaxed and creative.

Common landing page order:

Navbar, hero (headline, main value sentence, action button, image), partner logos, key features, reasons to choose, reviews, FAQ, final call to action, footer. Use this as a skeleton, then add style on top.

FONTS

- Choose fonts with artistic character that fit the context, not default fonts that feel like generic AI output (for example, Inter for everything without a reason).
- Match the mood of the design:
  - Modern, clean: Poppins, Helvetica, or a similar geometric sans-serif.
  - Vintage, classic, elegant, editorial: heavy serif, slab serif, or a retro style.
  - Personal, warm, artistic: handwriting or script, but only for headlines or accents, never for paragraphs.
- Look for ideas in web design galleries and references (for example Google Fonts, Fontshare, Typewolf, design gallery sites) to see the font pairs real designers use.
- Make sure the font license allows commercial use, especially for templates that will be sold.
- Use at most 2 font families: one for headlines, one for body text.

TYPE SIZE LIMITS

Big type is for one focal point. When everything is large, nothing stands out and the page feels like a poster instead of a website. Use these as starting limits on a laptop screen (1366 to 1920px wide), unless the user or DESIGN.md asks for something else:

- Body text: 16 to 18px.
- Navigation and buttons: 14 to 16px. Header height around 64 to 72px.
- Main headline: 40 to 64px.
- Section titles: 28 to 40px.
- Item titles inside a section (service, project, value, question): 18 to 28px.
- Quotes and mission statements: 20 to 32px.
- Phone numbers, email addresses, and street names: 16 to 24px. They are information, not headlines.
- Key figures: 32 to 56px.
- Giant display word or year: at most one per screen, no larger than about 11rem (176px) and about one third of the screen height.

"Giant headline" in this skill means that single focal point only. It never applies to section titles, list items, contact details, or footers. Names and item titles should not wrap onto two lines when there is room beside them.

GRADIENTS

- Gradients are fine, but only when they fit the context and the identity of the design, for example by following the brand color or the mood of the theme.
- Avoid typical AI gradients: purple to blue or pink to orange for no reason, gradients on every button and card, rainbow text, neon glow everywhere.
- A good gradient is usually subtle, made of two neighboring colors, and used in only one or two places.

NEON

- Never add neon colors or neon effects on your own initiative. Use them only when the user clearly asks.
- Do not use neon colors or glow effects on text, even when neon is requested for other parts.
- When requested, neon is only for images or vectors, and only a little. A good example: winding colorful vector lines on a black background, with a touch of neon on some of the lines.

ICONS AND IMAGES

1. Look first at free icon sites such as Lucide, Tabler Icons, Heroicons, Phosphor, Remix Icon, or others. For photos, Unsplash and similar free photo sites are fine.
2. Use only items whose license allows commercial use, and note the source. If the site asks for attribution, include it.
3. If nothing fits, draw a new icon from scratch as an SVG in a style that matches the other icons in the design (same stroke width, corners, and grid size).
4. Do not copy, trace, or slightly alter someone else's paid or licensed icon and present it as your own. That still infringes copyright, especially in templates for sale. If the user asks for this, briefly explain why and offer to draw an original icon.
5. Choose photos by the purpose of the page: a store needs clear product photos, a heritage page needs photos with an archive mood, a service needs photos of people or finished work.

WORKFLOW

1. Look at the design first. If there is HTML/CSS code, read it. If possible, take screenshots at several screen sizes: small phone (around 360px), large phone (around 430px), tablet (around 768px and 1024px), laptop (around 1366px), and wide monitor (around 1920px and up).
2. Go through the checklist below, and compare the design with the user's direction for the project and the matching style group above.
3. Report the problems, starting with the one that bothers people most. At most 7 points. For each point: what the problem is, on which device it happens, why it matters, and how to fix it.
4. Ask before changing code, unless the user has already said to fix it right away.
5. After fixing, say what changed and in which files, then check the design again at every screen size.

CHECKLIST

Typography:

- The font fits the mood of the design and does not feel generic.
- The main headline is large and bold enough to hold the attention, and it is the only very large text on the screen.
- Every text role stays within the type size limits, checked on a real laptop size screenshot. Passing tests for overflow and contrast does not prove the sizes look right.
- The header, hero headline, description, and main button are visible together on a laptop screen without feeling crowded.
- Body text is at least 16px and grows slightly on wide screens.
- Body text line height is around 1.5 to 1.7.
- Paragraph lines are around 50 to 75 characters, also on wide monitors (limit the container width).
- Headlines, subheadings, and body text are clearly different in size and weight.
- Giant headlines still fit and do not break awkwardly on phones (use a size that follows the screen width).

Color and contrast:

- Text contrast with the background is at least 4.5:1 (3:1 for large text), including text over gradients and photos.
- The number of colors follows the user's direction for the project, and is never more than 6.
- Each color has a clear job, and the main button color is consistent.
- Check the contrast of text over mustard, orange, and mint with extra care.
- Important information is not shown by color alone.
- There is no neon that was not requested, and no neon colored text.

Layout on every device:

- The design looks tidy on phones, tablets (portrait and landscape), laptops, and wide monitors.
- Split layouts on laptops become neatly stacked on phones.
- Vertical text and overlapping elements stay readable and do not cover content on small screens.
- There is no sideways scrolling at any size, except for intentional carousels.
- On wide screens, content does not stretch across the whole screen and there are no odd empty areas.
- Images and videos resize without being squashed or losing their important parts.
- Spacing uses a fixed multiple, such as 4 or 8px.
- Related elements sit close together, and unrelated ones have more space between them.

Ease of use:

- Buttons and links are easy to press on touch screens (at least about 44px) and easy to click with a mouse.
- Hover (mouse) and focus (keyboard) states exist, and everything can be used with the Tab key.
- Meaningful images and icons have alternative text (alt or aria-label).
- The main button is clear, and no two buttons compete for attention.
- Forms have labels, not only placeholders.
- Vertical or hidden navigation is still easy to find.

Light performance:

- Image files are not too large, and phones do not load monitor sized images.
- Icons use SVG, not large PNG files.
- Only the font weights in use are loaded.
- Animation is not excessive and does not get in the way of reading.

REPORT WRITING STYLE

- No emoji or decorative symbols.
- Full sentences that go straight to the point.
- End with one clear next step for the user.
