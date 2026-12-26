# DodoLand Discount Overlay

A lightweight browser-based discount overlay for streams. It is built with plain HTML, CSS, and JavaScript and can be used as a browser source in OBS or another streaming tool.

## Features

- Transparent page background
- Configurable discount code
- Four screen positions
- Automatic show and hide cycle
- Responsive layout
- Reduced-motion support

## Usage

Open [overlays/index.html](overlays/index.html) directly or serve the project with a local web server.

For a local HTTP server, run:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080/overlays/` or add that URL as a browser source in OBS.

When hosted through GitHub Pages, include the repository name in the URL:

```text
https://listdo.github.io/dodoland/overlays/?code=dratchy&position=br
```

### Customize the overlay

Pass the discount code and position as query parameters:

For local use:

```text
http://localhost:8080/overlays/?code=DODO10&position=br
```

For GitHub Pages:

```text
https://listdo.github.io/dodoland/overlays/?code=DODO10&position=br
```

| Parameter | Values | Default | Description |
| --- | --- | --- | --- |
| `code` | Any text | `DEFAULT` | Discount code displayed in the overlay |
| `position` | `br`, `bl`, `tr`, `tl` | `br` | Bottom-right, bottom-left, top-right, or top-left |

## Behavior

The overlay initially waits one animation frame before appearing. It stays visible for 30 seconds, hides for 150 seconds, and then repeats.