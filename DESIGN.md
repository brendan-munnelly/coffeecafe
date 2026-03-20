# Design System Strategy: Editorial Artisanal

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Urban Hearth."** 

Dublin is a city of rain-slicked cobblestones and warm, hidden refuges. This design system rejects the sterile, flat "SaaS" aesthetic in favor of a high-end editorial experience that feels like a premium lifestyle magazine. We move beyond the grid by utilizing **intentional asymmetry**—overlapping high-resolution coffee photography with serif typography that bleeds off-center. We aren't just building a menu; we are curating an atmosphere. The goal is "Tactile Digital": a UI that feels like heavy-stock paper and steamed milk.

## 2. Colors
The palette is rooted in the "Tonal Brew" philosophy, moving from the depth of a double-shot espresso to the lightness of frothed oat milk.

*   **Primary (`#271310`) & Primary Container (`#3e2723`):** These represent our deep espresso tones. Use these for high-impact moments and primary actions to anchor the user’s eye.
*   **Secondary (`#3f6653`) & Secondary Container (`#beead1`):** Our Irish forest green. These are accents of vitality, used for sustainability callouts, fresh ingredients, or "Open" status indicators.
*   **Surface Hierarchy (`surface-container-lowest` to `highest`):** We abandon flat white. The background (`#fff8f4`) is a warm cream. Use `surface-container-low` (`#fcf2ea`) for sectioning and `surface-container-highest` (`#ebe1da`) for interactive cards.

**The "No-Line" Rule:** 
Strictly prohibit 1px solid borders for sectioning. We define space through color. A "Card" should not have an outline; it should be a `surface-container-low` block sitting on a `surface` background.

**The "Glass & Gradient" Rule:** 
For floating navigation or "Order Now" bars, use Glassmorphism. Apply `surface` with a 70% opacity and a 12px backdrop blur. For Hero sections, utilize a subtle linear gradient from `primary` to `primary-container` to give the dark areas a "velvet" texture.

## 3. Typography
We pair the intellectual weight of a serif with the functional clarity of a geometric sans-serif.

*   **Display & Headline (Newsreader):** This is our "Editorial Voice." Use `display-lg` (3.5rem) for hero statements and brand storytelling. Newsreader's high-stroke contrast conveys artisanal sophistication. Do not be afraid to use tight letter-spacing (-0.02em) for large headings to create a "locked-in" look.
*   **Title & Body (Manrope):** This is our "Functional Voice." Manrope provides an urban, clean counter-balance. Use `body-lg` for descriptions of flavor profiles and `label-md` for technical data like origin elevations or roast dates.
*   **The Hierarchy Rule:** Never use the serif for functional UI (buttons, inputs). Serifs are for *feeling*; Sans-serifs are for *doing*.

## 4. Elevation & Depth
In this design system, depth is "baked in" rather than "pasted on."

*   **The Layering Principle:** Instead of shadows, use "Tonal Stacking." Place a `surface-container-lowest` card on top of a `surface-container` background to create a subtle lift. This mimics the layering of stationery on a wooden table.
*   **Ambient Shadows:** When an element must float (e.g., a modal), use an ultra-diffused shadow: `box-shadow: 0 20px 40px rgba(31, 27, 23, 0.06)`. Note the color: we use a tint of `on-surface` (`#1f1b17`), never pure black.
*   **The "Ghost Border" Fallback:** If a layout feels too loose, use a "Ghost Border"—the `outline-variant` (`#d3c3c0`) at 15% opacity. It should be felt, not seen.
*   **Glassmorphism:** Apply a `1.5rem` (xl) corner radius to glass containers to soften the urban edge.

## 5. Components

### Buttons
*   **Primary:** Solid `primary` (`#271310`) with `on-primary` text. Use `0.75rem` (md) rounding. No shadows.
*   **Secondary:** `secondary-container` background with `on-secondary-container` text. Perfect for "Add to Cart" or "Loyalty Points."
*   **Tertiary:** No background, just `on-surface` text with a `label-md` weight.

### Cards & Lists
*   **Forbid Dividers:** Do not use lines to separate menu items. Use `spacing-4` (1.4rem) of vertical white space or a subtle background shift to `surface-container-low`.
*   **Editorial Cards:** Use `surface-container-highest` with wide padding (`spacing-6`). If an image is included, allow it to bleed to one edge while the text sits on a high-contrast container.

### Chips
*   **Selection:** Use `secondary-fixed` for selected roast levels. Use `0.5rem` (DEFAULT) rounding for a modern, architectural feel rather than a "pill" shape.

### Input Fields
*   **Styling:** Use `surface-container-highest` as the fill. No bottom line. The label should be `label-sm` sitting 0.5rem above the input area. Focus state is a simple `primary` ghost border (20% opacity).

### Relevant Custom Components
*   **The "Roast Meter":** A horizontal bar using a gradient from `tertiary-fixed` to `primary` to indicate the darkness of the coffee bean.
*   **The "Brew Guide" Stepper:** A vertical list using `surface-variant` dots and `body-sm` typography to guide the user through pour-over instructions.

## 6. Do's and Don'ts

*   **DO:** Use asymmetrical layouts. Place a large `display-sm` heading overlapping a high-quality photo of a latte.
*   **DO:** Use the full breadth of the spacing scale. High-end design requires "breathing room."
*   **DON'T:** Use pure black (`#000000`) or pure white (`#ffffff`). Use the provided `primary` and `surface` tokens to maintain the warm, organic atmosphere.
*   **DON'T:** Use standard "Material Design" shadows. They are too aggressive for an artisanal cafe brand.
*   **DO:** Ensure all text passes WCAG 2.1 contrast ratios. Specifically, ensure `secondary` text on `surface` remains legible for older patrons.