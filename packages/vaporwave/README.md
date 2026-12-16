# Vaporwave

Pastel pink and turquoise. Each key has a pink outline and a hard cyan shadow,
and the strip fades from pink to blue. The focused workspace is violet in light
mode and cyan in dark mode, where everything moves to deep purple with pale
yellow text. Hovering lifts a key and opening a popup presses it.

Text is set in Avenir Next and the clock in Osaka, both shipped with macOS.

## Pixel clock

The preview shows a clock with the **Time** presentation role, which gives it a
cyan key in light mode and a pink one in dark mode, set in Osaka. To get it,
select the clock in **Settings → Widgets**, open **More** and set **Presentation
role → Time**. In JSON, add `"role": "time"` to the clock widget. Without the
role, the clock looks like the other keys.
