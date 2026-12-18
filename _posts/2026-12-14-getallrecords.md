---
layout: post
title: "New in Low Baseline Support: IndexedDB getAllRecords()"
tags: baseline-low indexeddb
---

[caniuse](https://caniuse.com/?search=getallrecords) · [mdn](https://developer.mozilla.org/en-US/search?q=IndexedDB getAllRecords()) · [spec](['https://w3c.github.io/IndexedDB/#dom-idbindex-getallrecords', 'https://w3c.github.io/IndexedDB/#dom-idbobjectstore-getallrecords'])

The `getAllRecords()` method of `IDBObjectStore` and `IDBIndex` return records and their primary keys from an IndexedDB store or index. The records can be read in batches and in reverse order. The `getAllRecords()` methods speed up read operations on large datasets.

### Source features

- ``api.IDBIndex.getAllRecords`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.IDBIndex.getAllRecords)
- ``api.IDBObjectStore.getAllRecords`` [[mdn]](https://developer.mozilla.org/en-US/search?q=api.IDBObjectStore.getAllRecords)
