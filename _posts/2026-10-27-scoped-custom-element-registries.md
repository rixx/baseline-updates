---
layout: post
title: "New in Low Baseline Support: Scoped custom element registries"
tags: baseline-low custom-elements
---

[caniuse](https://caniuse.com/?search=scoped-custom-element-registries) · [mdn](https://developer.mozilla.org/en-US/search?q=Scoped custom element registries) · [spec](['https://html.spec.whatwg.org/multipage/custom-elements.html#custom-elements-api', 'https://dom.spec.whatwg.org/#element-custom-element-registry'])

The `CustomElementRegistry()` constructor creates a new custom element registry that's separate from the global `window.customElements` registry. Creating more than one registry is useful for multiple custom elements that have the same tag name to coexist.

### Source features

- ``api.CustomElementRegistry.CustomElementRegistry`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.CustomElementRegistry.CustomElementRegistry)
- ``api.CustomElementRegistry.initialize`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.CustomElementRegistry.initialize)
- ``api.Document.customElementRegistry`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.Document.customElementRegistry)
- ``api.Element.customElementRegistry`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.Element.customElementRegistry)
- ``api.HTMLTemplateElement.shadowRootCustomElementRegistry`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.HTMLTemplateElement.shadowRootCustomElementRegistry)
- ``api.ShadowRoot.customElementRegistry`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.ShadowRoot.customElementRegistry)
