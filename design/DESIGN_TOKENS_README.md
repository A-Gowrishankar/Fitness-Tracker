Design Tokens & Tailwind Integration

Files created:
- `frontend/src/styles/design-tokens.css`  — CSS variables for the entire design system.
- `frontend/tailwind.config.js` (updated) — extended with theme tokens (colors, radii, spacing, shadows).

How to use tokens in the project

1) Import the CSS tokens globally
   In `frontend/src/main.jsx` or a global CSS file, import `design-tokens.css` (already imported `theme.css`; you can import this too):

   import './styles/design-tokens.css';

2) Use CSS variables directly in styles or components
   Example (inline style or CSS):

   .my-cta { background: var(--grad-primary); color: white; border-radius: var(--radius-md); }

3) Using tokens with Tailwind
   The `tailwind.config.js` was extended with static values that match the token set.
   If you want Tailwind utilities to directly read CSS variables, you can set plugin/theme values to `var(--color-primary)` etc.

   Example in a component:
   <button className="bg-primary text-white rounded-md px-4 py-2">Primary</button>

4) Mapping components to tokens
   - Buttons: `.btn-primary` uses `--grad-primary` and `--shadow-glow`.
   - Cards: `.card-surface` uses `--color-surface` and `--shadow-soft`.
   - Inputs: `.input-surface` uses `--color-border` and focus styles.

Accessibility & Motion
- Respect `prefers-reduced-motion`: reduce or disable non-essential animations.
- Use the CSS variables for focus rings and accessible color contrast checks.

Next steps
- (Optional) Replace static colors in `tailwind.config.js` with CSS var references to have a single runtime source.
- Build a small component library (Storybook) using these tokens to ensure visual consistency.

If you want, I can now:
- Generate a `tailwind.tokens.js` snippet mapping CSS vars to Tailwind's theme with `colors: { primary: 'var(--color-primary)' }`.
- Create example components implementing the new tokens (e.g., `QuadrantCard`, `DashboardHeader`).
