# Third-party components

Isopod Measure is a single HTML file with no bundled libraries. Two external resources are requested by the browser at run time:

| Resource | Purpose | Licence | When it is loaded |
|---|---|---|---|
| [UTIF.js](https://github.com/photopea/UTIF.js) 3.1.0 (via cdn.jsdelivr.net) | Decoding of TIFF photographs | MIT | Only when a TIFF file is opened |
| [DM Mono](https://fonts.google.com/specimen/DM+Mono) and [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) (via Google Fonts) | Interface typefaces | SIL Open Font License 1.1 | At page load; the page falls back to system fonts if unavailable |

Photographs are never sent to these services: only the library and font files are downloaded. Without an internet connection the tool works for JPEG and PNG files; TIFF support needs the connection.
