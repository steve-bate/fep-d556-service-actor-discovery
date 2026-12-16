# FEP-d556: Server-Level Actor Discovery Using WebFinger

**Status:** FINAL · **Type:** implementation · **Author:** Steve Bate

## Overview

Server-level [ActivityPub](https://www.w3.org/TR/activitypub/) actors support
server-wide functionality rather than representing an individual user or a bot.
Examples include signing fetch requests for authorized fetch, relay support,
server announcements, moderation, and object attribution.

This FEP specifies how to discover a server-level actor's URI using
[WebFinger](https://tools.ietf.org/html/rfc7033): query the server prefix as the
`resource` parameter and look for a link whose `rel` is
`https://www.w3.org/ns/activitystreams#Service` and whose `type` is
`application/activity+json`. The link's `href` is the server-level actor URI.

The proposal also describes:

- Using `rel=self` when there is no ambiguity between a server-level actor and a
  user actor on a single-actor server.
- Disambiguating multiple server-level actor links with standard WebFinger link
  properties.
- Known implementations, including Mastodon (which implements a similar
  mechanism with account-based URIs), FIRM, Streams, and Mitra, and how they
  differ from this proposal.
- Related work such as [FEP-2677](https://w3id.org/fep/2677) and its use of
  NodeInfo instead of WebFinger.

## Files

- [`fep-d556.md`](fep-d556.md) — the proposal

## The FEP

- Document: <https://github.com/steve-bate/fep-d556-service-actor-discovery/blob/main/fep-d556.md>
- Repository: <https://github.com/steve-bate/fep-d556-service-actor-discovery>
- Discussion: <https://github.com/steve-bate/fep-d556-service-actor-discovery/issues>

## License

This work is released under [CC0 1.0 Universal](LICENSE.md) (public domain dedication).
See [LICENSE.md](LICENSE.md).
