```markdown
# Design System Document: DRCBS Cyber Security

## 1. Overview & Creative North Star: "The Sentinel Pulse"
This design system is built upon the North Star of **"The Sentinel Pulse."** In the high-stakes world of cybersecurity, we move away from static, "fortress-like" UI and toward an experience that feels alive, intelligent, and perpetually vigilant. 

To achieve a premium, Web3-inspired aesthetic, the system breaks the traditional "SaaS template" by utilizing **intentional asymmetry** and **tonal depth**. We don't use lines to define space; we use light and layering. The interface should feel like a high-end command deck—sophisticated, dark-mode first, and rhythmically balanced with neon accents that guide the eye to critical data points.

---

## 2. Colors & Surface Architecture
The palette is rooted in a deep, void-like `background` (#0e0e13), punctuated by high-energy neon `primary` (#8ff5ff) and `secondary` (#bf81ff) accents.

### The "No-Line" Rule
Standard 1px borders are strictly prohibited for sectioning. Structural boundaries must be defined solely through:
- **Tonal Shifts:** Moving from `surface` to `surface-container-low`.
- **Negative Space:** Using generous, deliberate padding to group elements.
- **Luminance Gradients:** Subtle radial glows behind key content blocks to lift them from the background.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of "Smart Glass." Depth is achieved by nesting containers:
1. **Foundation:** `surface-dim` (#0e0e13) for the base canvas.
2. **Sub-Sections:** `surface-container-low` (#131319) for large layout blocks.
3. **Interactive Elements:** `surface-container-highest` (#25252d) for cards or inputs.
4. **Floating Objects:** Use `surface-variant` with a backdrop-blur (12px–20px) to create the signature glassmorphism effect.

### Signature Textures
Main CTAs and Hero sections must utilize a **"Pulse Gradient."** Transition from `primary` (#8ff5ff) to `primary-container` (#00eefc) at a 135-degree angle. This adds a "soul" to the interface that flat colors cannot replicate.

---

## 3. Typography: Editorial Authority
We utilize a triple-font system to balance futuristic tech with professional readability.

*   **Display & Headlines (Space Grotesk):** This is our "Command" typeface. Its geometric, open terminals feel high-tech and authoritative. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for hero headlines to create a bespoke, editorial feel.
*   **Secondary/Body (Manrope):** Our "Information" typeface. Manrope offers excellent legibility at small scales. Use `body-md` (0.875rem) for most data-heavy interfaces.
*   **Labels (Inter):** Reserved for technical metadata and micro-copy. Its neutrality ensures it doesn't compete with the brand's personality.

**Hierarchy Tip:** Contrast `display-md` (Space Grotesk) with `label-md` (Inter, All Caps, Monospaced-style tracking) to create a high-end "dashboard" aesthetic.

---

## 4. Elevation & Depth
Depth is not a shadow; it is a state of light.

*   **The Layering Principle:** To lift a card, place a `surface-container-highest` element on top of a `surface-container-low` section. The contrast in hex values provides all the "border" the user needs.
*   **Ambient Shadows:** For floating modals, use a shadow with a blur of 40px and 4% opacity. The color should be `secondary` (#bf81ff) to simulate the purple "glow" of a neon display reflecting off a surface.
*   **The "Ghost Border" Fallback:** If a container sits on an identical background color, use a 1px stroke of `outline-variant` (#48474d) at **15% opacity**. It should be felt, not seen.
*   **Glassmorphism:** Apply to navigation bars and floating action cards.
    *   **Fill:** `surface-container` at 60% opacity.
    *   **Blur:** 16px.
    *   **Edge:** A top-down linear gradient stroke (0.5px) from `primary` (20% opacity) to transparent.

---

## 5. Components

### Buttons
*   **Primary:** A vibrant gradient from `primary` to `primary-dim`. `xl` roundedness (0.75rem). No border. Text is `on-primary-fixed` (Deep Teal).
*   **Secondary:** Ghost style. No background fill. `Ghost Border` at 20% opacity. On-hover, fill with `surface-container-highest`.
*   **Tertiary:** Text-only with a trailing futuristic icon (e.g., a slim chevron or a "+" symbol).

### Cards & Lists
*   **Forbid Dividers:** Never use horizontal lines to separate list items. Use a 4px vertical gap and a slight `surface-container` hover state.
*   **Dynamic Data Cards:** Use `surface-container-low` backgrounds with a "corner-accent" gradient—a 2px thick, 24px long line of `secondary` color in the top-right corner to denote "active monitoring."

### Input Fields
*   **Text Inputs:** Background `surface-container-lowest`. Bottom-only border (2px) using `outline-variant`. On focus, the border animates to the `primary` neon cyan.
*   **Chips:** Use `secondary-container` with `on-secondary-container` text. Keep them small and utilize `full` roundedness (9999px) for a "capsule" look.

### Cybersecurity-Specific Components
*   **Threat Meter:** A circular gauge using `tertiary` (#7e98ff) for safe states and `error` (#ff716c) for alerts.
*   **Node Grid:** A subtle background pattern using `outline-variant` at 5% opacity, creating a 32px square grid that reinforces the "Cyber" theme.

---

## 6. Do's and Don'ts

### Do:
*   **DO** use "Breathing Room." Increase margins by 1.5x what you think is necessary.
*   **DO** use `tertiary` (#7e98ff) for "Web3" or "Blockchain" related elements to differentiate from core security features.
*   **DO** ensure all glassmorphic elements have a `backdrop-filter: blur()` for legibility.

### Don't:
*   **DON'T** use 100% white (#ffffff) for body text. Always use `on-surface` (#f9f5fd) to reduce eye strain in dark mode.
*   **DON'T** use standard "Drop Shadows." They look muddy. Use tonal layering or tinted ambient glows.
*   **DON'T** use sharp corners. Stick to the `xl` (0.75rem) or `lg` (0.5rem) scale to maintain a "SaaS/Modern" approachability.
*   **DON'T** clutter. If a screen has more than three "glow" effects, remove two. Glow should be a reward, not a distraction.```