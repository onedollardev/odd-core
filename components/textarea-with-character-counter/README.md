# Textarea with Character Counter · One Dollar Dev 1.0.0

## Start
Open index.html locally. Copy the component markup into your page and load style.css first, then script.js. The oddScope and oddDemo classes are preview layout only; keep a single oddScope wrapper around related ODD components when embedding.

## Behavior
Extend Textarea with configurable maxlength, a visible current/maximum counter and helper text. Use the native value and maxlength behavior; update on input and form reset, including paste and composition. Document that JavaScript/native maxlength count UTF-16 units unless a grapheme implementation is deliberately added. Associate helper/counter accessibly; announce limit warnings politely rather than every keystroke. Include disabled and initial-value examples.
Counts UTF-16 code units, matching native maxlength. Set disabled on the textarea for unavailable state.

## Integration
window.ODDCore["textarea-with-character-counter"].init(root) initializes a new root and returns an idempotent API. Call api.destroy() before removing/remounting. Public extra API: native controls and odd:change events.
odd:ready identifies component, version, contractVersion and instanceId. odd:change adds value and source. No global Field runtime is required. Native controls remain the value source where present. The host application owns persistence and any network, upload or navigation effects.

## Styling and accessibility
Inherited --odd-* tokens; #086eea accent; neutral surfaces; 4px corners except functional circular forms. Scoped odd-* classes and data-odd-* hooks. Respect visible focus, names, labels and reduced motion. Preserve semantic heading levels when embedding. A Chromium smoke-check was performed for launch-candidate review; Firefox, Safari and screen-reader integration remain unverified. This is not a WCAG certification claim.

## Files and license
This package contains index.html, style.css, script.js, README.md, LICENSE.txt and component.json. A separate marketplace preview is not included. MIT licensed; see LICENSE.txt.
