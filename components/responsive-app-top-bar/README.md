# Responsive App Top Bar · One Dollar Dev 1.0.0

## Start
Open index.html locally. Copy the component markup into your page and load style.css first, then script.js. The oddScope and oddDemo classes are preview layout only; keep a single oddScope wrapper around related ODD components when embedding.

## Behavior
Build a semantic header with a generic app label/home link, small navigation and a named utility action. Use flex layout and a narrow-screen disclosure toggle with aria-expanded/controls; keep links real, current location marked and focus visible. Escape closes the mobile disclosure and restores toggle focus. Avoid proprietary logos and fixed viewport positioning in the gallery; keep it contained in a miniature app shell.


## Integration
window.ODDCore["responsive-app-top-bar"].init(root) initializes a new root and returns an idempotent API. Call api.destroy() before removing/remounting. Public extra API: native controls and odd:change events.
odd:ready identifies component, version, contractVersion and instanceId. odd:change adds value and source. No global Field runtime is required. Native controls remain the value source where present. The host application owns persistence and any network, upload or navigation effects.

## Styling and accessibility
Inherited --odd-* tokens; #086eea accent; neutral surfaces; 4px corners except functional circular forms. Scoped odd-* classes and data-odd-* hooks. Respect visible focus, names, labels and reduced motion. Preserve semantic heading levels when embedding. A Chromium smoke-check was performed for launch-candidate review; Firefox, Safari and screen-reader integration remain unverified. This is not a WCAG certification claim.

## Files and license
This package contains index.html, style.css, script.js, README.md, LICENSE.txt and component.json. A separate marketplace preview is not included. MIT licensed; see LICENSE.txt.
