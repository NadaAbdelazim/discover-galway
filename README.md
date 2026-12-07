# Discover Galway

A Web Design and Client Side Scripting group assignment by Nada Abdelazim (x26175398) and Fionnuala Wilkins (x26142660).

Higher diploma in Cybersecurity, National College of Ireland (2026).

## Coursework performance demonstration

GitHub Pages publishes the root of `main` at https://nadaabdelazim.github.io/discover-galway/.
The isolated `performance-demo.html` route is a labelled experiment, not historical
site performance. Its deliberately slow baseline (commit `00fe097`) uses an uncompressed 1200 x 800
PNG of the existing photograph and parser-blocking JavaScript. It does not use
CPU busy loops or extra tracking. The normal homepage remained usable throughout.
The final demo and homepage use 480, 800 and 1200 pixel WebP variants, JPEG fallback,
explicit image dimensions, high image fetch priority and a Bootstrap CDN preconnect.
The demo's script is now deferred; the original homepage already used `defer`.
The oversized PNG is removed from the final deployment but retained in baseline history.

Compare this same public route before and after optimization in PageSpeed Insights,
using both Mobile and Desktop. Save the report URLs, timestamps, Lighthouse settings,
commit revisions, metrics and genuine screenshots. These are lab measurements, not
real-user field data. CDN versus local hosting is not inherently a speed comparison.
The demo remains `noindex` intentionally; its SEO score is not a measure of the normal
homepage's indexability. Do not compare the artificially degraded demo with historical
production performance.
