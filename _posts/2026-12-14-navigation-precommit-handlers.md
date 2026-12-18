---
layout: post
title: "New in Low Baseline Support: Navigation precommit handlers"
tags: baseline-low navigation
---

[caniuse](https://caniuse.com/?search=navigation-precommit-handlers) · [mdn](https://developer.mozilla.org/en-US/search?q=Navigation precommit handlers) · [spec](https://html.spec.whatwg.org/multipage/nav-history-apis.html#dom-navigationinterceptoptions-precommithandler)

The `precommitHandler` callback option to `NavigateEvent`'s `intercept()` method returns a promise that defers navigation until the promise resolves. You can use this to change the navigation's URL, state, and history before navigation occurs.

### Source features

- ``api.NavigateEvent.intercept.precommitHandler_option`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.NavigateEvent.intercept.precommitHandler_option)
- ``api.NavigationPrecommitController`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.NavigationPrecommitController)
- ``api.NavigationPrecommitController.redirect`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.NavigationPrecommitController.redirect)
- ``api.NavigationPrecommitController.addHandler`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.NavigationPrecommitController.addHandler)
