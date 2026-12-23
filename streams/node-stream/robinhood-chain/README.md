---
description: >-
  View the Robinhood Chain Sequencer Feed and access benchmarks, endpoints, and
  setup guides.
metaLinks:
  canonical: ./
  alternates:
    - >-
      https://app.gitbook.com/s/QJcHRn7SY50Ny5UQhXHy/streams/node-stream/robinhood-chain
---

# Robinhood Chain Sequencer Feed Integration

The Robinhood Chain Sequencer Feed is a real-time WebSocket stream published by the Robinhood Chain Sequencer. Nodes and trading systems use it to receive ordered block data, track the latest chain state, and preserve more processing time for latency-sensitive applications such as arbitrage, order flow analysis, quantitative trading, sniping, and copy trading.

The official Robinhood Chain mainnet Sequencer Feed endpoint is:

```
wss://feed.mainnet.chain.robinhood.com
```

BlockRazor provides low-latency Sequencer Feed services compatible with the official integration method. You can receive sequential blocks through a local node with a Node-required Feed.

### How BlockRazor Reduces Feed Delivery Latency

BlockRazor uses regional access points, optimized network routing, and underlying delivery infrastructure to distribute Robinhood Chain Sequencer Feed data to nodes. You can see the benchmark [here](https://docs.blockrazor.io/streams/node-stream/robinhood-chain/sequencer-feed#benchmark).

### Frequently Asked Questions

#### What is the Robinhood Chain Sequencer Feed?

The Robinhood Chain Sequencer Feed is a real-time WebSocket stream published by the chain's sequencer. It provides ordered block data to nodes and compatible clients, allowing systems to track the latest chain state without waiting for the same information to become available through ordinary RPC queries.

#### Is BlockRazor the official Robinhood Chain Feed?

No. The official Feed is operated by Robinhood Chain. BlockRazor provides an independent service compatible with the official integration method and uses regional access points and optimized delivery infrastructure to improve Feed delivery speed and stability.

#### Does 0 ms in the benchmark mean there is no latency?

No. `0 ms` is a relative measurement indicating that the Feed delivered a matching block first in the comparison. It does not mean that the absolute transmission time from the Robinhood Chain Sequencer to the client was zero.
