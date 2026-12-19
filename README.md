# Metal and Via Current Limit Calculator

**English** · [简体中文](./README.zh-CN.md)

Estimate the maximum current (**Imax**) a metal trace or a single via can carry at a given junction temperature. This offline calculator uses **TSMC N12** electromigration (EM) rules and shows the formula and rule behind each result.

## How to use it

1. Open the [calculator file](./em-current-calculator-tsmcN12.html), click the download icon in the upper right, and open the saved HTML file in your browser. No installation is required.
2. Select the junction temperature (结温, default 110 °C). Enter widths (宽度) and lengths (长度) in µm. Results update as you change the inputs.

| Section | Inputs | Result |
| --- | --- | --- |
| Metal (金属布线层) | Metal layer, width and length. AP needs only the width. | Current limit for the trace in mA |
| Via (过孔) | Via level, type and size, plus the length and width of the metal above and below. RV needs no metal dimensions. | Current limit **per via** in mA |

**需过孔阵列** means “via array required.” The displayed limit applies to each via only when the array meets the rule.

## Adapt it to another process

Fork this repository and use the HTML file as a template. Update the layer definitions, metal and via rules, and temperature factors for your process. You can also give an AI assistant the template, your requirements, and process information you have permission to share.

Check representative cases and rule boundaries against your process manual. Use your process-specific EM signoff flow for final verification.
