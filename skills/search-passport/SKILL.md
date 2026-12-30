---
name: search-passport
description: "Check whether localized pages identify each other correctly through hreflang declarations. Use for a multilingual launch review with HTML excerpts, sitemap entries or recorded responses."
---

# Search Passport • Language links

Work from the pages and annotations the user provides. Ask for the final public URLs, intended language or regional codes and one comparable set of pages, such as the same article in three languages. Do not fetch a site or change its settings. For a question about market coverage from search results, use global-search-radar instead.

## Make a map

Give each page a row. Across the columns put every intended locale. Enter the absolute destination declared for each locale, keeping the original path and query intact. Identify whether the evidence is HTML, a response header or a sitemap. Record incomplete evidence as unknown. Do not treat a navigation menu or a canonical tag as an alternate declaration.

1. On each row, check that the page includes itself under its own language tag. Check language and optional region codes against the intended audience. An optional x-default entry can handle unmatched visitors.
2. For every directed link from page A to page B, inspect B's declarations for the matching return to A. Flag a missing return only when B's declarations are available. Name both URLs and the missing code.
3. Flag conflicting destinations for one locale. If response evidence is available, mark broken pages, redirect targets, indexing restrictions and unexpected canonical choices separately. Do not infer the final status of a URL from markup alone.

For example, a French guide names itself and its Italian translation. The Italian guide lists only itself. Hold the pair for correction. Add the French alternate on the Italian guide and verify both directions in the next export.

Report what can ship, what needs a correction and what could not be inspected. Treat search visibility as a separate question. Without country-level performance data, leave regional reach unknown even for a complete map.

<!-- SPDX-License-Identifier: MPL-2.0
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->
