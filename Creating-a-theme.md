# Creating a theme

A theme is one UTF-8 CSS file, up to 1 MiB. The host loads it after the base stylesheet on every screen, including sign-in. Start with the semantic custom properties on `:root`. Any property you leave out keeps its Parchment value.

Save this as **Night Shift.css**. It changes the canvas, type, and controls and turns off the paper textures. The built-in high-contrast palette still takes over when a player enables High contrast.

```css
:root {
  --surface-canvas: #e6eff1;
  --surface-raised: #f7fbfc;
  --surface-muted: #c9dade;
  --text-primary: #152d34;
  --text-secondary: #38535a;
  --action: #23596c;
  --action-dark: #143f51;
  --action-light: #78b9c9;
  --text-on-action: #fff;
  --font-display: 'Trebuchet MS', sans-serif;
  --font-body: system-ui, sans-serif;
  --focus: #005bb5;
  --surface-canvas-blots: none;
  --surface-canvas-fractal: none;
  --surface-canvas-noise: none;
}
```

In **Manage → Settings → Display**, choose **Upload CSS**, then select **Night Shift** in **Theme**. Uploading the same filename again replaces that theme. If it's active, open browsers pick up the edit. The host keeps both the file and the selection after a restart. Choose **Parchment** to return to the original design. **Parchment** and **Dystopia** are reserved names.

## Which tokens to change

| What you're styling | Tokens and how they're used |
| --- | --- |
| Pages and panels | `--surface-canvas` is the page behind the content. `--surface-raised` fills cards and fields. `--surface-muted` fills secondary and disabled controls. Pair all three with `--text-primary` and `--text-secondary`. |
| Shell and navigation | `--surface-surround` is the outer page. `--surface-shell` and `--surface-nav` fill shell chrome and navigation. `--surface-dark` fills inverse panels and toasts. Check `--text-on-dark` and `--text-on-dark-muted` on those dark surfaces. |
| Actions and links | `--action` fills primary controls. `--action-dark` is both the hover fill and link text on normal surfaces. `--action-light` highlights activity. Check `--text-on-action` on both button fills and the danger fill. `--accent-on-action` colors initials on filled badges. |
| Accents and feedback | `--accent`, `--accent-strong`, `--accent-light`, and `--accent-cool` color decorative details, frames, and role art. `--status-danger`, `--status-warning`, `--status-success`, and `--status-info` carry the corresponding feedback states. |
| Textures and overlays | `--surface-canvas-blots`, `--surface-canvas-fractal`, and `--surface-canvas-noise` accept a CSS image, gradient, or `none`. Each has a matching `-opacity` token. `--surface-wash` and `--surface-veil` tint smaller surfaces. `--surface-backdrop` dims the page behind dialogs. |
| Borders and depth | `--control-border`, `--choice-border`, `--control-inverse-border`, and `--frame-line` are colors. `--border-subtle` and `--border-strong` take a complete border value. `--control-radius` rounds fields and buttons. `--shadow` and `--shadow-small` take a box shadow. `--frame-inset` colors the entry card's inset edge, and `--surface-message-own` fills the current player's chat bubbles. |
| Type and spacing | `--font-display` covers headings, navigation, and buttons. `--font-body` covers running text and forms. The scale runs from `--font-size-xs` through `--font-size-3xl`. Large text multiplies `--font-size-root` by 1.2. `--space-1` through `--space-8` set shared spacing. Keep `--target-size` at least 44px. |
| Keyboard focus | `--focus` is the color. `--focus-ring` is the full outline and `--focus-offset` sets its distance from the control. Test a native select too. It takes its two-pixel ring color directly from `--focus`. |

## Cascade, contrast, and assets

The base palette lives in `Web/src/lib/styles/tokens.css`. Components derive local properties such as `--button-background` from the semantic roles. Use the semantic names for changes that should travel across the app. Ordinary selectors and media queries work too. Component markup and Svelte-generated class names can change between releases.

For a dark theme, set `color-scheme: dark` on `:root` so native controls match. Put high-contrast adjustments in `:root[data-contrast='high']`. Test with Large text and High contrast separately and together. Aim for 4.5:1 for normal text and 7:1 in high contrast. Keep paper or scanline effects out of the high-contrast reading surface and honor `prefers-reduced-motion` if you add animation.

Only the stylesheet is uploaded. Use gradients, system fonts, bundled same-origin assets with root-relative URLs, or embedded data images. The app's content policy blocks external stylesheets, fonts, and images. For a complete dark theme, see `Host/internal/features/owner/dystopia.css` in the source tree.
