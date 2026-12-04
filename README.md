# Iron Tacitus content

Published writing for [irontacitus.com](https://irontacitus.com), with full public version history.

## Business need

Readers and clients can see how every piece was written and changed over time. One Markdown source produces the web page and the accessible PDF, so the two never drift apart.

## How it works

1. Drafts start in Google Docs.
2. Finished pieces are committed here as Markdown with front matter.
3. A GitHub Action publishes each merge to `main` to WordPress through the REST API and builds a tagged PDF (Pandoc to Typst, checked with veraPDF).
4. Each published page links back to its file history here.

## Structure

```
streams/
  data-mdm/
  marketing-ops/
  small-business/
  behind-the-build/
  practical-ai/
philosophy/
journal/
```

## Front matter

```yaml
title:
slug:
stream:      # data-mdm, marketing-ops, small-business, behind-the-build, practical-ai, philosophy
lens:        # business or technical (none for philosophy)
topic:
summary:
related: []  # slugs of related items
```

## Branches

| Branch | Publishes to |
|---|---|
| `develop` | Working drafts, not published |
| `qa` | Staging site |
| `main` | irontacitus.com |

## Rules

- No personal data and no secrets in this repository.
- Every image has alt text written to the brand book's alt text guide.
- Every video page carries its full transcript.

## License

All rights reserved. See [LICENSE](LICENSE).
