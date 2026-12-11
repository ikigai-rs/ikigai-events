# Relayed entries a receiver can verify without trusting the relay

**Status:** design note, 2026-12-11 (ledger #4922). Nothing here is built. It is to be picked up
when an evidence export starts, and it departs from ikigai-core's
[`docs/design/events-and-resources.md`](https://github.com/ikigai-rs/ikigai-core/blob/main/docs/design/events-and-resources.md)
in one place, said in "Where this departs from the design" below.

## The gap, reproduced

The relay (`crates/ikigai-events-relay`, ledger #4118) signs each webhook delivery with Standard
Webhooks: an HMAC-SHA256 under a secret that the relay and the receiver share. That signature
says the delivery came from someone holding the secret. It does not say the entry is the one
its author's log holds. The relay, or anyone else with the secret, can sign any body under an
entry's `webhook-id`, and the receiver accepts it.
`a_relay_signature_verifies_an_altered_entry_as_readily_as_the_original` in
`crates/ikigai-events-relay/tests/signature.rs` shows this: two different bodies for the same
entry both verify under the specification's reference verifier. A connector or SSE delivery has
no signature at all.

So today a receiver that wants a feed's entries as their author wrote them has to trust every
relay in between. An evidence export, a record handed to someone outside ikigai to rely on
later, cannot rest on that.

## The model it borrows

AT Protocol has the same problem. Records reach consumers through relays (the firehose), and a
consumer verifies them without trusting the relay. Three points carry over:

- **The author's host signs, not the relay.** Each repository commit is signed by the
  account's signing key. The commit covers the root of the repository's Merkle search tree, so
  one signature covers every record by content address.
- **The key is found from the author's identity, not from the message.** The signing key is
  in the account's DID document, which the consumer resolves on its own. A key that arrives in
  the message would prove nothing.
- **The relay carries the signed bytes unchanged.** It may filter, batch and re-frame them, and
  it may drop or withhold them. It cannot change them without breaking the signature.

ikigai has its own building blocks for each point: `ikigai-sign` signs and verifies (Ed25519
and ES256, the signature an RDF graph), `ikigai-secret` keeps keys, and `ikigai-log` seals
already chain signed checkpoints over a sequence of entries. This note puts those together and
copies no standard.

## What is signed

There are two layers. Each covers something the other cannot.

### 1. The entry statement: one signature per entry

The owner of the atom signs a short **entry statement** for each entry it appends. That owner is
the host that assigns the entry its position: ikigai-layers for a layer entry, ikigai-ledger
for a transition. The statement binds:

| field | from | why it is bound |
|---|---|---|
| the entry IRI | `Entry` (`urn:layer:{layer}:entry:{id}`, `urn:iki:ledger:{ledger}:transition:seq:{n}`) | names the atom the signature is about |
| the feed's source | `Feed` | the event key is the digest of (source, entry IRI), so a receiver's dedupe and the signature name the same thing |
| the position `seq` | the owner's log | a relay cannot reorder entries or renumber them |
| the feed epoch, if any | `FeedEpoch` | a restored feed's entry cannot pass for one from the current epoch |
| the entry type | the entry's class | a relay's filter decides by `type`, so the type must not be open to change |
| the attribution | `prov:wasAttributedTo` | who the host says wrote it, as recorded by the host (a claim the host vouches for, not the author's own signature) |
| the content digest | the stored representation's bytes, by tagged digest (`sha256:{hex}` as `ikigai-sign` writes it, or core's `b3:`) | covers the payload without putting it in the statement |

The signature covers **the bytes the owner stored**, through their digest. It never covers a
re-serialization. The CloudEvents JSON the relay sends is a lowering made after signing. It is
not canonical, and a receiver does not need it to be: the receiver checks the digest against
the payload bytes it receives.

The signature is `ikigai-sign`'s signature graph over the statement's bytes, signed through
`urn:sign:sign` under `urn:cap:sign`. The statement's text form is the one new spelling this
needs. It belongs in the `ikigai-events` identifiers crate, with shared vectors the Python,
TypeScript and .NET faces pin, like every other name here. It is a fixed line form of the fields
above, not a new canonicalization. RDF canonicalization (RDFC-1.0) was considered and set
aside, because the statement is a handful of named values, not a graph whose blank nodes need
labeling.

### 2. The feed seal: a signed checkpoint over a run of entries

An entry signature proves an entry is authentic. It cannot prove that nothing between two
entries is missing. For that, the owner also signs **seals** over its feed, as `ikigai-log`
does: every N entries or T seconds, a seal over the tagged chain hash of the entry statements
since the previous seal, naming the previous seal. This is the counterpart of AT Protocol's
signed commit over the repository root. A plain hash chain is enough here because a feed is
append-only and read in order, so it needs no search tree.

A receiver with every entry from seal K to seal K+1 can show the run is complete and in order.
A receiver that holds only some of them, for example a filtered subscription, can show each
entry is authentic, but not that the run is complete. That limit is real and is stated here on
purpose. A filter that passes over entries is the subscription's choice, and the seal does not
pretend otherwise.

## Who signs, and with what key

- **The owner of the atom signs**, under its own key, named as a resource (`key=urn:secret:…`)
  and kept by `ikigai-secret`. It never signs under the relay's key or the webhook secret.
- **The relay signs nothing about the entry.** It keeps its Standard Webhooks signature, which
  still means what it means today: this delivery came from this relay.
- **A person's own signature is out of scope.** If an author signs their content themselves,
  that signature is part of the content: data the receiver may check, carried unchanged inside
  the payload the host's digest already covers.

## How a receiver finds the key

The key never comes from the delivery. A `sig:signer` inside a relayed signature graph names
the key that made the signature. It does not show that key belongs to the feed's owner. A
receiver binds a feed's source to its owner's public key in one of two ways, and never through
the relay:

1. **Pinned.** The receiver's configuration holds the public key for each source it accepts
   (SPKI, PEM or DER, as `ikigai-sign` reads them), obtained from the owner out of band.
   Recommended first, because it needs nothing new.
2. **Read from the owner.** The owner publishes its current public key as a resource beside the
   feed (proposed name `urn:layer:{layer}:key`, for review), read straight from the owner's door
   or mount, not through the relay. `ikigai-sign` refuses `https:` keys, so that read is the
   receiver's own request to the owner and stays visible.

**Rotation** follows the seal chain: the owner signs a key statement (new key, valid from seal
K) under the old key, and the receiver accepts the new key only by that chain. **Revocation** of
a compromised key is an open question below. The chain alone cannot handle it, because the
attacker holds the old key too.

## What the relay may change, and what it may not

| the relay may | the relay may not |
|---|---|
| lower the entry to a CloudEvent, in JSON or binary mode, and frame it for a webhook, connector or SSE | change any field of the entry statement: IRI, source, `seq`, epoch, type, attribution or content digest |
| add its own transport headers and its own Standard Webhooks signature, with its own `webhook-timestamp` | change the payload bytes the digest covers (they travel as `data_base64` whenever the stored bytes are not already exactly the JSON `data`) |
| retry, delay, batch, and deliver more than once (dedupe is by event key) | drop the entry signature or the seal for an entry it delivers (a receiver that requires them refuses such a delivery) |
| skip entries its subscription's filter passes over | present a filtered run as complete (a seal shows the run had more entries) |
| carry the signature graph and the latest seal as CloudEvents extension attributes (proposed `iksig` and `ikseal`, for review, beside `ikseq` and `ikepoch`) | sign the entry statement itself, or change the key a receiver is meant to check against |

In short, the relay can still withhold or delay entries. A signature cannot stop that, as in
AT Protocol, but a seal lets the receiver detect it. Everything else the relay might change, the
receiver detects.

## The rules this keeps

- **Authority never travels with an event.** A valid owner signature shows where the entry came
  from and that it is unchanged. It grants nothing. The receiving door's grant decides what the
  entry may do, exactly as for the relay's signature today.
- **Event payloads are data, never instructions.** Verifying a payload does not make it a
  command.
- **A cut is never an event.** Seals cover entries in a feed. A golden-thread cut is not
  signed, sealed or relayed.
- **No private copy of a standard.** Signatures and digests come from `ikigai-sign` (and core's
  `b3:` content id), and the statement's text form gets shared vectors.
- **One direction of dependency.** The statement's spelling lives in `ikigai-events`, which
  still links no signer, network or broker client. Signing happens in the owner's host and
  verification in the receiver's, each through `urn:sign:*`.

## Where this departs from the design

Section 5.4 of the design maps provenance outward as CloudEvents attributes, and section 6.3
has the relay sign deliveries. Neither has the owner of the atom sign anything. This note adds
that signature: a second signature, the owner's, beside the relay's. It does not replace the
relay's signature. The reason is the export case: a record that has left ikigai has to be
checkable by someone who trusts no one along the way.

## Open questions

1. **Revocation.** How a receiver learns that a key was compromised. Candidates: a short-lived
   key per epoch, or a revocation resource the receiver reads from the owner. Undecided.
2. **Digest.** `sha256:` (ikigai-sign's tagged form, what `ikigai-log` seals use) or core's
   `b3:` (what event keys use). One must be chosen and pinned. Leaning `sha256:`, so a seal and a
   log seal join on `sig:contentHash`.
3. **Seal cadence for a feed** (N and T), and whether the layer feed's `wait=` read returns the
   latest seal.
4. **The statement's line form** and its vectors in `crates/ikigai-events/tests/vectors/`.

## Follow-ups when an evidence export starts (not filed by this note)

- The entry statement's type and vectors in `ikigai-events`.
- Owner signing and seals in ikigai-layers and ikigai-ledger, through `urn:sign:sign`.
- The relay carrying `iksig` and `ikseal` unchanged. The CloudEvents lowering keeps payload
  bytes exact.
- A verifier for receivers, through `urn:sign:verify`, with a pinned key per source.
