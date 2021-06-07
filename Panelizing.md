Am ok with default panelizer in EasyEDA if I use a micro usb connector that doesn't have downturned edges! Saves a lot of work, although I might come back to it someday...



Following Clough42's excellent instructions here. https://www.youtube.com/watch?v=UNSda6lv4cM

  * Set Canvas Origin so everything is positive
  * ~~Board outline on keepout layer?~~ Don't need it
  * Existing code: https://github.com/clough42/pcb-tools/blob/master/bom-panelizer/src/main/java/com/clough42/bom/panelizer/panelizer/Panelizer.java

Running into issues with James' BOM Panelizer...rewrite using Python?

### Rewrite
  * Dropdown for each board designer? Select proper columns and formatting without parsing or guessing.
  * Ideally HTML + javascript so it's self hosted on Github and has no security issues.
    * https://github.com/evanplaice/jquery-csv. Example using string? http://jsfiddle.net/koldev/QJu2Y/

#### Optional
  * Offset for bottom and top rail?

## JLCPCB questions
  * Do I need side strips? Does it make your job easier?
  * Is there any way to easily increase the size of my board but avoid interfering overhanging components like micro usb?