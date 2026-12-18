---
layout: post
title: "New in Low Baseline Support: Explicit resource management"
tags: baseline-low
---

[caniuse](https://caniuse.com/?search=explicit-resource-management) · [mdn](https://developer.mozilla.org/en-US/search?q=Explicit resource management) · [spec](https://tc39.es/proposal-async-explicit-resource-management/)

The `using` and `await using` declarations and the `dispose` and `asyncDispose` symbols manage the lifecycle of resources such as file handles and streams. The `DisposableStack` and `AsyncDisposableStack` objects can group, dispose, and coordinate dependencies between multiple disposable resources.

### Source features

- ``javascript.builtins.Symbol.dispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.Symbol.dispose)
- ``javascript.builtins.Symbol.asyncDispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.Symbol.asyncDispose)
- ``javascript.builtins.AsyncDisposableStack`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack)
- ``javascript.builtins.AsyncDisposableStack.@@asyncDispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.@@asyncDispose)
- ``javascript.builtins.AsyncDisposableStack.AsyncDisposableStack`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.AsyncDisposableStack)
- ``javascript.builtins.AsyncDisposableStack.adopt`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.adopt)
- ``javascript.builtins.AsyncDisposableStack.defer`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.defer)
- ``javascript.builtins.AsyncDisposableStack.disposeAsync`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.disposeAsync)
- ``javascript.builtins.AsyncDisposableStack.disposed`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.disposed)
- ``javascript.builtins.AsyncDisposableStack.move`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.move)
- ``javascript.builtins.AsyncDisposableStack.use`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncDisposableStack.use)
- ``javascript.builtins.AsyncIterator.@@asyncDispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.AsyncIterator.@@asyncDispose)
- ``javascript.builtins.DisposableStack`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack)
- ``javascript.builtins.DisposableStack.@@dispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.@@dispose)
- ``javascript.builtins.DisposableStack.DisposableStack`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.DisposableStack)
- ``javascript.builtins.DisposableStack.adopt`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.adopt)
- ``javascript.builtins.DisposableStack.defer`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.defer)
- ``javascript.builtins.DisposableStack.dispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.dispose)
- ``javascript.builtins.DisposableStack.disposed`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.disposed)
- ``javascript.builtins.DisposableStack.move`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.move)
- ``javascript.builtins.DisposableStack.use`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.DisposableStack.use)
- ``javascript.builtins.Iterator.@@dispose`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.Iterator.@@dispose)
- ``javascript.builtins.SuppressedError`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.SuppressedError)
- ``javascript.builtins.SuppressedError.SuppressedError`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.SuppressedError.SuppressedError)
- ``javascript.builtins.SuppressedError.error`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.SuppressedError.error)
- ``javascript.builtins.SuppressedError.suppressed`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.builtins.SuppressedError.suppressed)
- ``javascript.statements.await_using`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.statements.await_using)
- ``javascript.statements.using`` [[mdn]](https://developer.mozilla.org/en-US/search?q=javascript.statements.using)
