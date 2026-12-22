# Project context

This is an Elyx design project. `.elyx` files contain the designs, and
`elyx.json` contains project settings.

## About this project

A consumer app with a mobile-sized sign-up screen as its starting point. Audience:
individual users who want a fast, low-friction account. Goal: one clear primary
action per screen.

### Design language

- Palette (`tokens/colors.elyx`, group `ui`): neutral slate text and surfaces with a
  single indigo accent (`accent`). Use `danger` only for errors.
- Spacing and radii (`tokens/sizes.elyx`, group `size`): 4px steps from `space-xs`
  to `space-xxl`; corners use `radius-s` and `radius-m`; controls are
  `control-height` (48px) tall.
- Type scale (`tokens/typography.elyx`, group `typography`): display 28, body 16,
  label 14, caption 13. No font files are bundled yet, so text uses the system font.
- Light appearance only for now.

### Where to start

- `controls/`: button (primary and secondary), text field, labeled divider.
- `blocks/`: app mark (`brandMark`) and auth header (`authHeader`).
- `screens/signUp.elyx`: the sign-up screen, built from the components above.

## Structure

A sensible structure to follow when creating components is to place them in directories like these:
    controls/
    blocks/
    screens/
    flows/
    resources/
        assets/
        fonts/

- 'controls' contains buttons, toggles, text fields, and other small interface elements.
- 'resources/assets' contains images and icons, and 'resources/fonts' contains fonts.
- 'blocks' contains larger reusable pieces such as dialogs, popovers, navigation bars, and panels.
- 'screens' contains the complete windows or pages that make up the product.
- 'flows' brings screens together to explain a journey or product behavior.

## Working in this project

- Follow the patterns in existing `.elyx` files.
- Preserve the project's established design language and conventions.
- Keep this file current as the project evolves.
