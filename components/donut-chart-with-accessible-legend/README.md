# Donut Chart with Accessible Legend · One Dollar Dev 1.0.0

## Start
Open index.html locally; no build step, framework or CDN. Load style.css before script.js. Copy component markup and relevant CSS into your app under one odd-scope wrapper. odd-demo and odd-demo__canvas are presentation only.

## Behavior
Render original SVG segments from configurable nonnegative numeric values; compute proportions and handle zero total without division errors. Pair the chart with a visible legend and accessible table/list containing exact names and values. Keep labels and exact values available independently of color. Add a local dataset toggle for the preview, emitting odd:change. Do not rely on hover for essential data or invent analytics. The current preview uses grayscale segments; review whether additional visual patterns are needed before release.


## Integration
window.ODDCore["donut-chart-with-accessible-legend"].init(root) initializes a new root and returns an idempotent API. Call api.destroy() before removing/remounting. Public extra API: setData(data).
odd:ready identifies component, version, contractVersion and instanceId. odd:change adds value and source. No global Field runtime is required. Native controls remain the value source where present. The host application owns persistence and any network, upload or navigation effects.

## Styling and accessibility
Inherited --odd-* tokens; #086eea accent; neutral surfaces; 4px corners except functional circular forms. Scoped odd-* classes and data-odd-* hooks. Respect visible focus, names, labels and reduced motion. Preserve semantic heading levels when embedding. A Chromium smoke-check was performed for launch-candidate review; Firefox, Safari and screen-reader integration remain unverified. This is not a WCAG certification claim.

## Files and license
This package contains index.html, style.css, script.js, README.md, LICENSE.txt and component.json. A separate marketplace preview is not included. MIT licensed; see LICENSE.txt.
