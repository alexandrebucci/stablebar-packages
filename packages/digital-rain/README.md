# Digital Rain

Green code on a black screen. In dark mode, the strip is streaked with darker
and lighter columns like falling code, text and symbols glow green, and the
focused workspace lights up. Light mode is green ink on pale paper. App icons
take the text color.

Text is set in PT Mono, which ships with macOS.

## Bright clock

The preview shows a clock with the **Time** presentation role, which gives it a
black key with pale green digits. To get it, select the clock in **Settings →
Widgets**, open **More** and set **Presentation role → Time**. In JSON, add
`"role": "time"` to the clock widget. Without the role, the clock looks like the
other keys.
