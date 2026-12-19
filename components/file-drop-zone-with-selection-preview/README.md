# File Drop Zone with Selection Preview · One Dollar Dev 1.0.0

## Start
Open index.html locally. Copy the component markup into your page and load style.css first, then script.js. The oddScope and oddDemo classes are preview layout only; keep a single oddScope wrapper around related ODD components when embedding.

## Behavior
Build a drop zone backed by a visible or accessibly triggered native file input. Support keyboard browsing, dragover/drop and local selection display. Validate PDF MIME/extension and a configurable 10MB maximum; clear invalid selection and announce errors. Render filenames as text, support Remove and reset, and emit selected file metadata. Never claim upload completion; server validation/upload belongs to the host. This extends File Input.


## Integration
window.ODDCore["file-drop-zone-with-selection-preview"].init(root) initializes a new root and returns an idempotent API. Call api.destroy() before removing/remounting. Public extra API: getFile(), clear().
odd:ready identifies component, version, contractVersion and instanceId. odd:change adds value and source. No global Field runtime is required. Native controls remain the value source where present. The host application owns persistence and any network, upload or navigation effects.

## Styling and accessibility
Inherited --odd-* tokens; #086eea accent; neutral surfaces; 4px corners except functional circular forms. Scoped odd-* classes and data-odd-* hooks. Respect visible focus, names, labels and reduced motion. Preserve semantic heading levels when embedding. A Chromium smoke-check was performed for launch-candidate review; Firefox, Safari and screen-reader integration remain unverified. This is not a WCAG certification claim.

## Files and license
This package contains index.html, style.css, script.js, README.md, LICENSE.txt and component.json. A separate marketplace preview is not included. MIT licensed; see LICENSE.txt.
