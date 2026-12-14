# Color MCP Server

Color MCP converts and compares web colors. It runs locally as a Go executable
and communicates with your MCP client over standard input and output (stdio).

- [Quick start](QUICKSTART.md) to build the server, connect your client, and convert your first color.
- [Tool reference](#mcp-tools) for input schemas and examples.
- [Contributing](CONTRIBUTING.md) for development and documentation checks.

## Supported Color Formats

| Format | Examples | Description |
|--------|----------|-------------|
| HEX | `#FF0000`, `#FF000080` | Hexadecimal RGB/RGBA |
| RGB | `rgb(255, 0, 0)`, `rgb(100%, 0%, 0%)` | RGB color space |
| RGBA | `rgba(255, 0, 0, 0.5)` | RGB with alpha |
| HSL | `hsl(0, 100%, 50%)` | Hue, Saturation, Lightness |
| HSLA | `hsla(0, 100%, 50%, 0.5)` | HSL with alpha |
| HSB/HSV | `hsb(0, 100%, 100%)` | Hue, Saturation, Brightness/Value |
| OKLCH | `oklch(0.5 0.1 120)` | Perceptually uniform color space |
| LAB | `lab(50 50 50)` | CIE LAB color space |
| XYZ | `xyz(0.5 0.5 0.5)` | CIE XYZ color space |
| HWB | `hwb(0 0% 0%)` | Hue, Whiteness, Blackness |
| CMYK | `cmyk(0% 100% 100% 0%)` | Cyan, Magenta, Yellow, Key (Black) |

Use the lowercase format names in `target_format`. The conversion tools accept
both `hsb` and `hsv`, as well as `rgb`, `rgba`, `hsl`, and `hsla`.

## MCP Tools

| Tool | Required arguments | Optional arguments |
| --- | --- | --- |
| `convert_color` | `color` (string), `target_format` (string) | `preserve_alpha` (boolean, defaults to `true`) |
| `detect_format` | `color` (string) | None |
| `list_formats` | None | None |
| `compare_colors` | `color1` and `color2` (strings) | `detailed` (boolean, defaults to `false`) |
| `convert_colors_batch` | `colors` (non-empty array of non-blank strings), `target_format` (string) | `preserve_alpha` (boolean, defaults to `true`) |

The JSON examples below are the `params` objects for `tools/call`. The server
returns the shown text in `result.content[0].text`.

### Convert a color

```json
{"name":"convert_color","arguments":{"color":"#FF5733","target_format":"hsl"}}
```

```text
Input color: #FF5733 (format: hex)
Output color: hsl(10.588235294117647, 100%, 60%) (format: hsl)
Alpha preserved: true
```

See the [first conversion in the quick start](QUICKSTART.md#convert-your-first-color)
for RGB to OKLCH.

### Handle alpha

With the default `preserve_alpha: true`, the server carries alpha into formats
that support it. The `Alpha preserved` line reports the requested setting.

```json
{"name":"convert_color","arguments":{"color":"rgba(255, 0, 0, 0.5)","target_format":"hex"}}
```

```text
Input color: rgba(255, 0, 0, 0.5) (format: rgba)
Output color: #FF000080 (format: hex)
Alpha preserved: true
```

```json
{"name":"convert_color","arguments":{"color":"rgba(255, 0, 0, 0.5)","target_format":"rgb","preserve_alpha":false}}
```

```text
Input color: rgba(255, 0, 0, 0.5) (format: rgba)
Output color: rgb(255, 0, 0) (format: rgb)
Alpha preserved: false
```

### Detect a format

```json
{"name":"detect_format","arguments":{"color":"hsl(120, 100%, 50%)"}}
```

```text
Color: hsl(120, 100%, 50%)
Detected format: hsl
```

### List formats

```json
{"name":"list_formats","arguments":{}}
```

```text
Supported color formats:
hex, rgb, rgba, hsl, hsla, hsb, hsv, oklch, lab, xyz, hwb, cmyk
```

### Compare colors

The comparison reports perceptual difference in OKLCH and WCAG contrast.
Set `detailed` to include the component breakdown.

```json
{"name":"compare_colors","arguments":{"color1":"#000000","color2":"#FFFFFF"}}
```

```text
Color Comparison: #000000 vs #FFFFFF
Perceptual Difference: 1.000 ΔE
Verdict: different
Contrast Ratio: 21.00:1 (AAA)
```

```json
{"name":"compare_colors","arguments":{"color1":"hsl(350, 100%, 50%)","color2":"hsl(10, 100%, 50%)","detailed":true}}
```

```text
Color Comparison: hsl(350, 100%, 50%) (hsl) vs hsl(10, 100%, 50%) (hsl)

Perceptual Difference: 0.032 ΔE
Verdict: slightly different

Component Breakdown:
  Hue Difference: 20.0°
  Lightness Difference: 0.0%
  Saturation Difference: 0.0%

Contrast Ratio: 1.06:1
WCAG Grade: Fail
```

### Convert a batch

The server groups successful conversions under `Converted colors` and failed
conversions under `Errors`. Entries within each group can appear in any order.
Repeated input strings share an entry because results are keyed by input.

```json
{"name":"convert_colors_batch","arguments":{"colors":["#FF0000","rgba(0, 255, 0, 0.5)"],"target_format":"hex"}}
```

```text
Batch Conversion to hex
Alpha preserved: true
Total colors: 2

Converted colors:
  #FF0000 → #FF0000
  rgba(0, 255, 0, 0.5) → #00FF0080
```

## License

[MIT](LICENSE)

## Author

Created by Inky (@inky)

## Acknowledgments

- Color space conversion formulas based on CSS Color Module Level 4
- OKLCH implementation based on the work by Björn Ottosson
- Model Context Protocol specification
