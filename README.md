# Isopod Measure

A free, installation-free web application for measuring the **cephalothorax (CT) width** of terrestrial isopods (Isopoda: Oniscidea) from calibrated photographs.

- Runs entirely in the browser: a single self-contained HTML file, no server, no installation.
- Photographs are processed locally and are **never uploaded**.
- Scale calibrated on a ruler included in each photograph (or copied to photographs taken at the same magnification).
- Records the sex or stage of each animal (Male, Female, Gravid female, Juvenile).
- Exports a CSV file (European Excel or international format) and an annotated check image for quality control.

## Quick start

1. Download `isopod_measure.html` and open it in a modern web browser (Chrome, Firefox, Safari, Edge). Nothing has to be installed.
2. Click **Load photos…** or drag JPEG, PNG or TIFF files onto the viewer.
3. **1 · Scale** mode: click two tick marks of the ruler, as far apart as possible, and enter their real distance (mm or µm).
4. **2 · CT margin** mode: click the two lateral margins of the cephalothorax. The CT width is shown on the image and in the CT width panel.
5. Choose the sex/stage of the animal in the **Animal** panel.
6. Move to the next photograph (**Next →** or the right arrow key) and repeat. When all photographs share the same magnification, calibrate one and use **Use this scale for photos without a scale**.
7. Export with **Copy CSV** or **Download CSV**; **Check image** saves the annotated photograph.

Keyboard shortcuts: `1` scale mode, `2` CT margin mode, `←` `→` change photograph, `Backspace` removes the last point, `+` `-` `0` zoom.

## How the width is calculated

For two points with image coordinates (x₁, y₁) and (x₂, y₂), the distance in pixels is

    d = sqrt((x₂ − x₁)² + (y₂ − y₁)²)

The scale factor is `s = d_ruler / D_ruler` (pixels per mm), where `D_ruler` is the real distance entered by the user, and the CT width is

    W_CT = d_CT / s

Coordinates are stored at sub-pixel resolution (0.01 px) in the coordinate system of the original image, so they do not depend on the zoom level.

## Good practice

- Place the ruler in the same focal plane as the cephalothorax and photograph the animal in dorsal view, with the camera axis perpendicular to the plane.
- Use a long calibration segment (for a CT of about 6 mm, a 4–5 mm segment is better than 1–2 mm).
- Define the two CT margins with a clear protocol and apply it consistently, ideally by the same observer.
- Use unique file names: measurements are saved in the browser's local storage, identified by file name and image dimensions.
- Export results regularly; clearing the browser data deletes the saved measurements.

## Data and privacy

Nothing is sent to a server. See [THIRD_PARTY.md](THIRD_PARTY.md) for the two external resources requested by the browser (TIFF decoder, fonts).

## Citation

If you use Isopod Measure, please cite:

> Montesanto G (2026) Isopod Measure: a browser-based tool for measuring cephalothorax width in terrestrial isopods from calibrated photographs. *Biologia* [submitted]. Software archive: [DOI to be added].

A machine-readable citation is provided in [CITATION.cff](CITATION.cff).

## Licence

MIT. See [LICENSE](LICENSE).

## Author

Giuseppe Montesanto, Museum of Natural History, University of Pisa, Italy · giuseppe.montesanto@unipi.it · ORCID [0000-0001-8946-1185](https://orcid.org/0000-0001-8946-1185)
