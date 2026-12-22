# Build a usable design system

Start from the densest everyday view and one exception. Reuse project libraries and inspect computed styles before adding primitives. For a one-file prototype use scoped variables, shared selectors and native controls. For a larger product use its existing token and documentation pipeline.

## Define a small contract

| Layer | Decisions to record | Example for a compact work list |
| --- | --- | --- |
| Foundations | Scales, grid, font families, weights, radius, borders, elevation | 4/8/12/16/24/32 spacing, 1px dividers, elevation reserved for overlays |
| Semantic roles | Purpose, value or alias, foreground/background pairing | text/default, text/secondary, surface/base, surface/raised, border/control, action/primary, focus/ring |
| Typography | Role, size, line height, weight, wrapping and fallback | title 30/36, section 18/24, body 16/24, metadata 14/20. Use scalable units in implementation. |
| Layout | Max width, column priorities, gaps, overflow and collapse behavior | Keep the test action reachable when a two-column layout stacks. |
| Components | Anatomy, variants, sizing, accessible name, keyboard behavior and state ownership | A switch has a stable name, checked state, visible focus and immediate effect or explicit pending state. |
| Patterns | How components combine to complete a task | List → edit dialog → validation → save → updated row with restored focus |

These example values are starting points for this density. Derive the actual choices from brand, language, device and content. Keep foundation values replaceable. Alias components to semantic roles so changing a brand color does not accidentally change the meaning of success. Introduce component-specific tokens only for intentional differences.

## Build and prove it

1. Inventory duplicates by job. Choose one canonical button, field, icon set and feedback pattern for each repeated need. Document intentional exceptions. Extend existing primitives before adding dependencies.
2. Render the default, focus, hover where relevant, disabled, invalid, pending and recovery states using the same example data. Pair every icon-only action with an accessible name. Use consistent view boxes, stroke weight and optical alignment. Make an entire target usable even when its glyph is small.
3. Measure text contrast on actual backgrounds. For WCAG AA aim for at least 4.5:1 for normal text and 3:1 for large text. Check meaningful control boundaries and focus visibility separately. Inspect zoom, text expansion, touch, reduced motion and supported themes.
4. Test the same component twice in different contexts. Reorder records, remove the first one and insert an unknown type. Colors and icons that convey identity must follow the record. Verify post-action focus, overflow, long translations and destructive confirmations.
5. For a reusable system, show a specimen or existing story with implementation paths and documented variants. For a small prototype keep the specimen in the real interface. A second documentation screen or token library needs a concrete consumer.
