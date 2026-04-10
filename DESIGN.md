# Design System Document: The Sovereign Protocol

## 1. Overview & Creative North Star
### The Creative North Star: "The Sovereign Protocol"
This design system moves beyond the generic "SaaS Dashboard" to establish an aesthetic of **Cold Precision**. It is a visual manifestation of high-stakes cybersecurity—where the raw, unyielding nature of a terminal interface meets the sophisticated grid discipline of Swiss international style. 

We are not building a website; we are building a "Command Center." The design breaks the "template" look through **intentional asymmetry**, high-density data visualization, and a hierarchy that prioritizes rapid cognitive processing. We embrace the tension between technical brutalism (sharp corners, monospaced type) and editorial luxury (generous negative space, bespoke tonal shifts).

---

## 2. Color & Tonal Architecture
The palette is rooted in a "Low-Light Operational Environment." It uses high-contrast accents against deep, layered neutrals to simulate the glow of a high-end mainframe.

### The Palette
*   **Surface Foundation:** `surface` (#111418) is our absolute base. 
*   **The Accents:** `primary_container` (#00FF94) is our primary "Action" green. `secondary_container` (#00CEFE) is used for "Information" and "Data." `tertiary_container` (#FFD5D1) is reserved exclusively for "Breach" or "Critical" alerts.

### The "No-Line" Layout Rule
To achieve a premium feel, **1px solid borders are prohibited for sectioning.** Structural boundaries must be defined solely through background color shifts. 
*   Place a `surface_container_low` section on a `surface` background to define a sidebar.
*   Use `surface_container_highest` only for transient elements like tooltips or floating HUDs.

### Surface Hierarchy & Nesting
Treat the UI as a series of nested physical layers. 
*   **Base:** `surface_dim` (#111418)
*   **Mid-Level Modules:** `surface_container_low` (#191C20)
*   **Active Modules:** `surface_container` (#1D2024)
This creates "nested depth" without the clutter of lines.

### Signature Textures: Neon Bleed
For main CTAs or Hero sections, use a subtle linear gradient transitioning from `primary_fixed` to `primary_fixed_dim`. This provides a visual "soul" and mimics the phosphor decay of vintage high-end monitors.

---

## 3. Typography
Our typography is a dialogue between **The Swiss** (Space Grotesk) and **The Precision** (Inter).

*   **Display & Headlines (Space Grotesk):** These are our "Editorial Technical" weights. Use `display-lg` and `display-md` for high-impact numbers and critical system statuses. The wide apertures of Space Grotesk provide the "Swiss" character.
*   **Body & Utility (Inter):** For complex documentation and data logs, use Inter. It provides maximum legibility at small scales. 
*   **Labels (Space Grotesk Label-md/sm):** Always uppercase with a 5% letter-spacing increase to mimic the look of monospaced hardware labels.

---

## 4. Elevation & Depth
In this system, depth is a product of **Tonal Layering** and **Light-Bleed**, not traditional shadows.

### The Layering Principle
Depth is achieved by "stacking" the surface tiers. A `surface_container_lowest` card sitting on a `surface_container_low` section creates a natural, "etched" look.

### Ambient Glows (Replacing Shadows)
Traditional drop shadows are forbidden. When a floating HUD effect is required, use an "Ambient Glow." 
*   **Shadow Color:** Use a tinted version of `primary` or `secondary` at 5% opacity.
*   **Blur:** Extra-diffused (32px to 64px) to simulate light emitting from the screen.

### The "Ghost Border" Fallback
If a container requires a border for accessibility (e.g., a data table), use a **Ghost Border**:
*   **Token:** `outline_variant` at 15% opacity. 
*   **Requirement:** It must be 1px and never 100% opaque.

### Glassmorphism & HUDs
Use semi-transparent surface colors with a `backdrop-filter: blur(12px)`. This makes the layout feel like a sophisticated "Heads-Up Display" integrated into the system rather than a series of flat boxes.

---

## 5. Components

### Buttons: "The Actuator"
*   **Shape:** 0px radius (Sharp Corners).
*   **Primary:** Background `primary_container`, text `on_primary_container`. State change: Add a 4px `primary` outer glow on hover.
*   **Secondary:** Ghost style. 1px border using `outline_variant`. On hover, the background fills with `surface_bright` at 10% opacity.

### Terminal Inputs
*   **Style:** No background fill. A 1px bottom border using `primary`.
*   **The Cursor:** Include a blinking 2px wide block cursor at the end of active text strings to reinforce the "terminal" aesthetic.
*   **Labels:** Use `label-sm` (Space Grotesk) positioned strictly above the input.

### Cards: "Data Modules"
*   **Design:** Forbid the use of divider lines. 
*   **Separation:** Use vertical white space (8px, 16px, 24px) or subtle background shifts between `surface_container` and `surface_container_high`.
*   **Accent:** Use a 2px vertical "Status Bar" on the extreme left edge of the card using `primary` or `secondary` tokens to indicate state.

### HUD Chips
*   **Selection:** Sharp-cornered boxes with `label-sm` text. 
*   **Interaction:** When selected, the chip should "invert"—background becomes `primary_container`, text becomes `on_primary_container`.

---

## 6. Do's and Don'ts

### Do:
*   **Embrace Monospace Alignment:** Align text and components to a strict 8px grid. If an element is off by 1px, it breaks the "Precision" illusion.
*   **Use Scanline Overlays:** Apply a very subtle, fixed-position SVG pattern of horizontal lines (3% opacity) over the entire UI to simulate a high-end monitor.
*   **Prioritize Density:** In cybersecurity, information density is a feature. Use `body-sm` for logs and secondary data.

### Don't:
*   **Don't use Rounded Corners:** 0px is the global rule. Rounded corners break the "Industrial" feel.
*   **Don't use Center Alignment:** This is a "Command Center." Use left-aligned, asymmetrical layouts to create a sense of professional urgency.
*   **Don't use Standard Shadows:** Never use a black #000000 shadow. It muddies the deep `surface` colors. Use tonal glows or nothing at all.