# Macros How-To
You can find the write-up on configuring the macros to support your setup [here](https://github.com/iAmbrosius/fbl-macros/wiki/Macros-How-To).

Do note that several macros are dependent on other modules to function.

# Visual improvements with CustomCSS and Luminous UI
The [Custom CSS Rules module](https://foundryvtt.com/packages/custom-css/) is a lifesaver when something breaks visually. In addition I feel that the [Luminous UI module](https://foundryvtt.com/packages/luminous/) fits the system's theme better overall.

With some customized CSS and the UI you can go from this:
[Picture of vanilla system]

To this:
[Picture of modded system]

The code snippets you can paste into the Custom CSS module are explained below.

## Custom CSS
Note that changes to CSS ONLY affect the world you activate the CSS module and copy the snippets into.

1. `#logo {display:none;}` - This removes the anvil Foundry logo.
2. `ol#controls.app.control-tools.flexcol {top: 0px;}` - This moves the tool bar up so it occupies the space of where the anvil logo was.
3. `body {font-family:IM Fell DW Pica;font-size:14px;--color-background:#f5f3f0;}` - This edits all white backgrounds to an off-white color. And changes the default font to the sheet font.
4. `.message {background: #f5f3f0 !important;}` - This fixes a white background on chat cards that is overwritten by the Luminous module.
5. `a.entity-link {background-color: rgba(0,0,0,0);border:none;}` - This removes the border and background of entity links.
6. `a.inline-roll {background-color: rgba(0,0,0,0);border:none;}` - This removes the same border and background from inline rolls.
7. `.editor-content {font-size:1.1em;;border:20px  solid transparent;border-image: url("/systems/forbidden-lands/asset/border-small.png") 20/10px round;}` - This styles Journal Entries and other TinyMCE editor boxes with the same border that surrounds the character sheets and chat boxes.


