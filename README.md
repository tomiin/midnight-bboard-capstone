# Multi-Post Bulletin Board

A bulletin board DApp on the [Midnight](https://midnight.network) network, written in
[Compact](https://docs.midnight.network). Track A capstone for the Midnight Academy.

The official [example-bboard](https://github.com/midnightntwrk/example-bboard) holds one
message at a time. Once someone posts, the board is occupied and nobody else can post
until it is taken down. This version holds up to five posts at once, each owned by
whoever posted it, and each one removable only by its owner.

## What changed

The original stored a single `message` and a single `owner`. This version stores a
`Post` record that pairs a message with its owner hash, keeps them in a `Map` keyed by
post id, and hands out ids from a counter that never reuses one.

```compact
export struct Post {
  message: Opaque<"string">,
  owner: Bytes<32>,
}

export ledger posts: Map<Uint<64>, Post>;
export ledger nextId: Counter;

witness localSecretKey(): Bytes<32>;

export circuit post(newMessage: Opaque<"string">): [];
export circuit takeDown(id: Uint<64>): Opaque<"string">;
```

Three guard rails enforce the rules: you cannot post to a full board, you cannot take
down a post that does not exist, and you cannot take down a post you do not own.

One design note. The original kept a global sequence number so repeated owner hashes
would not collide. Here each post already has a unique id, so the post id does that job
instead, which removed the need for a separate counter.

## Privacy

Your secret key never leaves your machine. What goes on chain is the message text and a
one way hash of the owner, and you cannot work backwards from the hash to the key.

Because each owner hash mixes the key with that post's unique id, two posts by the same
person produce two unrelated hashes. Someone watching the chain cannot tell they came
from the same author.

Taking a post down does reveal which id was removed, so an observer sees which post
disappeared, though not who removed it.

## Running it

Requires Node 20+, the Compact compiler, and Docker for the local network.

```bash
npm install
npm run build

# compile the contract
cd contract && npm run compact && npm test

# run against a local standalone network
cd ../bboard-cli && npm run standalone
```

The messages are public by design. This is a board for public notes, not private ones.

## Read this next

[`CAPSTONE.md`](CAPSTONE.md) is the full write up: the design decisions, what `disclose()`
actually means and where it is needed, what this does not do, and an honest account of
what slowed me down. I am self taught, and the parts that cost me the most time were
environment problems rather than the feature itself.

## Credit

Built on [midnightntwrk/example-bboard](https://github.com/midnightntwrk/example-bboard),
the official Midnight example. The single post board, the CLI, and the React UI come from
there. The multi post contract, its tests, and the UI changes to show many posts are mine.

Built on / for the [Midnight Network](https://midnight.network) using the
[Compact](https://docs.midnight.network) smart contract language.
