# Mainframe

A terminal for a big machine. In dark mode, text is phosphor green on black, the
focused workspace is a turquoise field and the clock a turquoise box. In light
mode, the strip is green-bar printout paper with ink-green text. App icons take
the text color.

Text is set in Andale Mono, which ships with macOS.

## Field clock

The preview shows a clock with the **Time** presentation role, which gives it a
navy field in light mode and a turquoise outline in dark mode. To get it, select
the clock in **Settings → Widgets**, open **More** and set **Presentation role →
Time**. In JSON, add `"role": "time"` to the clock widget. Without the role, the
clock looks like the other keys.
