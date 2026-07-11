# NeonToken

The center of the composition is a dark rounded rectangle with a rotating neon outline. The frame uses a layered construction: the animated color ring sits on the button's `::before` layer, while the inner surface is drawn above it with `::after`. This keeps the token area calm and readable while the outline carries the motion.

The border uses explicit equal-angle color stops every `22.5deg`, repeating the rainbow sequence twice around the full `360deg` circle. That keeps the outline from feeling biased toward only one or two colors on the long edges of the rectangle.

The default outline speed is `1x`, which maps to a `2.2s` rotation. The control rail below the token can slow the ring down, speed it up, or generate a new token. Hover and active states scale from the center, so the frame stays anchored instead of shifting position.

The surrounding interface stays intentionally quiet: a dark gridded backdrop, soft depth shadows, a glassy control rail, and a subtle focus glow for keyboard navigation.