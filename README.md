# System Design

A hands-on learning repo for system design. Each problem is a standalone project you work through from requirements to working code — building the architectural thinking that matters most as an engineer.

## Why System Design Matters

System design is about making the high-level decisions that determine whether a system works at scale, fails gracefully, and can evolve over time. AI can generate components and write boilerplate, but it cannot hold the full context of business constraints, team capabilities, and operational realities.

AI tools lack the judgment to:

- Choose between eventual consistency vs. strong consistency
- Decide when a message queue is overkill vs. essential
- Anticipate how a design decision today creates technical debt in 18 months

The engineer who can make these calls becomes **more valuable, not less**, as AI accelerates implementation speed. This repo builds that muscle.

## How to Make Progress

### The Weekly Practice Loop

1. **Pick a problem** from the roadmap below (go in order — they build on each other)
2. **Research** the problem space before jumping into design
3. **Work through RESHADED** — the framework in [CLAUDE.md](./CLAUDE.md) — to design the system on paper first
4. **Document** your design in the problem's `README.md`
5. **Build** a working implementation that demonstrates the core concepts
6. **Review** — does your implementation actually satisfy the requirements you defined?

Target **1 problem per week**. Depth beats breadth. A well-understood rate limiter teaches you more than skimming five problems.

### How to Think About Each Problem

Don't just memorize architectures. For every design decision, ask:

- **What am I giving up?** Every choice is a tradeoff. Name it explicitly.
- **What breaks at 10x scale?** Find the bottleneck before it finds you.
- **What's the simplest thing that works?** Start there, then add complexity only when justified.
- **How does this fail?** Design for failure modes, not just the happy path.

## Problem Roadmap

Work through these in order. Each tier builds on concepts from the previous one.

### Tier 1: Foundations

Core patterns — hashing, storage, rate limiting. These recur in every system you'll ever design.

| #   | Problem                  | Key Concepts                                         | Status |
| --- | ------------------------ | ---------------------------------------------------- | ------ |
| 1   | URL Shortener (TinyURL)  | Hashing, key-value storage, read-heavy systems       | [ ]    |
| 2   | Rate Limiter             | Token bucket, sliding window, distributed counting   | [ ]    |
| 3   | Paste Bin                | Object storage, content addressing, expiration       | [ ]    |

### Tier 2: Data & Retrieval

Searching, ranking, and serving data efficiently at scale.

| #   | Problem                  | Key Concepts                                         | Status |
| --- | ------------------------ | ---------------------------------------------------- | ------ |
| 4   | Autocomplete/Typeahead   | Trie, prefix matching, caching, ranking              | [ ]    |
| 5   | Web Crawler              | BFS/DFS, politeness, deduplication, distributed work | [ ]    |
| 6   | Notification System      | Fan-out, push vs. pull, message queues, priorities   | [ ]    |

### Tier 3: Real-Time & Social

Systems where data flows between users in real-time with complex relationships.

| #   | Problem                  | Key Concepts                                         | Status |
| --- | ------------------------ | ---------------------------------------------------- | ------ |
| 7   | Chat Application         | WebSockets, presence, message ordering, delivery     | [ ]    |
| 8   | News Feed (Twitter/FB)   | Fan-out on write vs. read, ranking, caching          | [ ]    |

### Tier 4: Infrastructure

The systems that other systems depend on.

| #   | Problem                  | Key Concepts                                         | Status |
| --- | ------------------------ | ---------------------------------------------------- | ------ |
| 9   | Distributed Cache        | Consistent hashing, eviction, replication            | [ ]    |
| 10  | Video Streaming          | CDN, adaptive bitrate, chunking, transcoding         | [ ]    |
| 11  | Search Engine            | Inverted index, ranking, crawling, query parsing     | [ ]    |

## Project Structure

Each problem is a **standalone project** — its own package with its own dependencies. You can `cd` into any problem directory, install, and run it independently.

```
system-design/
├── CLAUDE.md              # Mentor instructions & RESHADED framework
├── README.md              # This file — roadmap & philosophy
└── questions/
    ├── url-shortener/
    │   ├── README.md      # Design doc (RESHADED walkthrough)
    │   ├── package.json   # Standalone dependencies
    │   ├── tsconfig.json
    │   └── src/
    │       ├── app/       # Next.js app router
    │       └── lib/       # Core logic (algorithms, data structures)
    ├── rate-limiter/
    │   ├── README.md
    │   ├── package.json
    │   └── src/
    ├── auto-complete/
    │   ├── README.md
    │   ├── package.json
    │   └── src/
    └── ...
```

### Why Standalone Packages?

- **Isolation**: Each problem has its own dependencies. A rate limiter might use Redis; a chat app might use Socket.io. No dependency conflicts.
- **Focus**: When you're working on a problem, you're only thinking about that problem. No cross-contamination between designs.
- **Portability**: You can share or deploy any single problem without dragging along the entire repo.
- **Real-world practice**: Production systems are isolated services. This structure mirrors how you'd actually build.

### Working on a Problem

```bash
# Start a new problem
cd questions/url-shortener

# Install dependencies
npm install

# Run the dev server
npm run dev

# Run tests
npm test
```

### What Goes Where in Each Problem

| File/Dir       | Purpose                                                      |
| -------------- | ------------------------------------------------------------ |
| `README.md`    | Your design doc — walk through RESHADED, document tradeoffs  |
| `package.json` | Dependencies specific to this problem                        |
| `src/lib/`     | Core algorithms and data structures (the "system design" part) |
| `src/app/`     | Next.js UI to visualize and interact with your implementation |

The **README is the most important artifact**. The code demonstrates the concepts, but the design doc shows you can think through the problem. In an interview, you won't be writing a full app — you'll be explaining your design.

## Reference Numbers

Keep these in your head for estimation. They come up constantly.

### Latency

| Operation             | Time   |
| --------------------- | ------ |
| L1 cache reference    | 0.5 ns |
| L2 cache reference    | 7 ns   |
| Main memory reference | 100 ns |
| SSD random read       | 150 us |
| Read 1 MB from memory | 20 us  |
| Read 1 MB from SSD    | 300 us |
| Read 1 MB from HDD    | 6 ms   |
| Datacenter round trip | 500 us |
| Send 1 MB over 1 Gbps | 10 ms  |

### Data Units (Powers of 2)

| Unit | Bytes              | Power |
| ---- | ------------------ | ----- |
| KB   | ~1,000             | 2^10  |
| MB   | ~1,000,000         | 2^20  |
| GB   | ~1,000,000,000     | 2^30  |
| TB   | ~1,000,000,000,000 | 2^40  |
| PB   | ~10^15             | 2^50  |

### Quick Math

- 1 day = 86,400 seconds ~ 100,000 seconds
- 1 month ~ 2.5 million seconds
- 1 year ~ 30 million seconds
- 1M requests/day ~ 12 QPS
- 1B requests/day ~ 12,000 QPS

## Resources

### Books

- *Designing Data-Intensive Applications* by Martin Kleppmann (the bible)
- *System Design Interview* by Alex Xu (Vol. 1 & 2)

### Online

- [ByteByteGo](https://bytebytego.com/) — newsletter and YouTube
- [Hello Interview](https://www.hellointerview.com/)
- [System Design School](https://systemdesignschool.io/)
- [System Design Primer (GitHub)](https://github.com/donnemartin/system-design-primer)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) (free)
- [Grokking System Design](https://www.educative.io/courses/grokking-the-system-design-interview)
- [Design Gurus](https://www.designgurus.io/)

### References

- [RESHADED Framework](https://www.educative.io/blog/use-reshaded-for-system-design-interviews)
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/mwakaba2/8ad25dda8c71fe529855994c70743733)
