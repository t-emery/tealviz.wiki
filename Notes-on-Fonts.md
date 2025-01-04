When you load this library, it attempts to install fonts.

The automated installation process installs the fonts at the user level, not at the global system level.

This works fine for running ggplot code from the R console.

However, it may fail for rendering an RMarkdown or Quarto notebook, because the rendering engine is apparently only creating an isolated environment that only has access to system fonts, not user fonts.

Ideally, fonts should be installed systemwide for best results with RMarkdown rendering.