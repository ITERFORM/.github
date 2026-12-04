# ITERFORM ƨdɒ⅃

> The system is never merely built.  
> It participates in building what it becomes.

ITERFORM is an independent research and engineering laboratory. We build systems that retain ownership of their state, make their boundaries explicit, and remain understandable as they evolve.

Our work spans persistent memory, autonomous agents, inference engines, cryptographic infrastructure, private communication, research systems, and quantitative infrastructure.

Some projects grew out of one another. Others started with entirely different problems. They were never designed as parts of one platform. What connects them is a recurring instinct: when something important is opaque, over-centralised, or outside our control, we try to understand it, and, when necessary, build it ourselves.

## Selected Work

### [Mazemaker](https://mazemaker.online): Where it all began.

Agents forget. Mazemaker was built to change that.

It gives agents persistent memory: a knowledge structure that grows over time, connects information, handles changing facts, and consolidates what has been learned. Memories aren't isolated fragments waiting to be retrieved. They become part of a structure that continues to evolve.

Mazemaker was the foundation that made much of the subsequent agent work possible.

And the website is part of the work.

[mazemaker.online](https://mazemaker.online) is not just a product page. It's an interactive window into the system itself. Its 3D memory landscape is built from actual instance data. Visitors can explore the memory architecture, agent runtime, inference engine, benchmarks, and the engineering decisions behind them.

It goes further than presenting capabilities. The technical evidence ledger connects claims to source code, call paths, tests, measurements, and counterexamples. Missing measurements are marked as missing. Limitations are documented rather than hidden.

The presentation is deliberately ambitious, but it isn't decoration around an otherwise opaque product. The website makes the engineering tangible and gives people a way to explore the system for themselves.

### [Ariadne](https://github.com/ITERFORM/Ariadne): The thread through the maze.

Ariadne grew out of the work on Mazemaker and autonomous agents.

A native C++20 agent harness developed from the original Daedalus lineage, built around explicit execution state, managed context, runtime-discovered tools, knowledge routing, and persistent memory.

The idea is simple: an agent should be more than a conversation loop with tools attached. It should have a proper execution environment, understand what belongs in its context, and retain useful experience beyond the current session.

Ariadne brings the agent runtime under direct control, from inference transport and context management to tool execution and the terminal interface.

### [Limbo](https://github.com/ITERFORM/Limbo): The engine beneath the engine.

An independent inference engine, built from scratch in C++20 and CUDA.

Limbo takes control of the complete inference path: model loading, quantized computation, CPU/GPU execution, memory placement, attention state, speculative decoding, and model serving.

No embedded inference framework. No Python in the inference path. No external engine performing the forward pass.

It started with a very practical question: how much control can you get over inference when you build the machinery yourself, particularly on hardware that wasn't designed for models of this size?

Ariadne can run directly on Limbo, but both remain independent systems with explicit boundaries.

The maze came first. The thread came next. The engine followed.

### [Iris](https://github.com/ITERFORM/Iris): Messages between worlds.

Iris started with a simple question: what does a messenger actually need?

It didn't need a central server. The server went. It didn't need a public IP. The gateway moved behind Tor. It didn't need a conventional installation. It became a portable binary.

Iris is private, end-to-end encrypted messaging without a messaging service. Every endpoint owns its identity, keys, and conversations. The network carries encrypted messages without becoming the authority over the relationship between two people.

Identity isn't tied to a machine or network address. Gateways can move, devices can change, and connections can disappear. The identity remains with its owner.

Built around established cryptographic building blocks, with Tor integration, offline message queuing, and a portable native runtime.

Somewhere along the way, Iris stopped being just a messaging app and became an argument with the network.

### [Remainder](https://remainder.online): What plain search subtracts. Recursively.

Remainder is home to PULSE, a multi-source research engine built around a different idea of search.

A query shouldn't end with another ranked list of results.

PULSE fans out across independent sources, follows references inside the findings, and recursively explores where they lead. It connects discoveries through a traceable lineage, identifies corroborating sources, and keeps track of how information was found.

The difference is between seeing the result and understanding the path that led to it.

Local-first operation, user-owned model credentials, and an architecture designed to keep research and its underlying data under the operator's control.

### [ISOMORPH](https://github.com/ITERFORM/ISOMORPH): One market model. No simulation/live split-brain.

Full-stack, event-native trading infrastructure spanning market data, market microstructure intelligence, quantitative research, and high-performance execution.

ISOMORPH connects multi-venue market data acquisition, high-throughput event processing, native market intelligence, quantitative strategy research, historical event replay, and live execution within one consistent event model.

Python provides the research and strategy environment. Native C++ handles performance-critical market-data acquisition, processing, and real-time detection. HotSpine's shared-memory infrastructure connects the components. SQL Server provides the persistent backbone for exchange-wide market-data ingestion, capturing complete venue coverage, full-depth L2 order books, and high-volume event streams. The entire pipeline is engineered to handle extreme ingestion bursts under constrained hardware while maintaining microsecond timestamp precision, historical integrity, reproducibility, and auditability.

Historical research and live trading operate on the same event semantics, analytical logic, and strategy architecture. There is no separate simulation model that conveniently forgets about real market conditions.

Liquidity, order-book behaviour, spread, slippage, and execution quality are part of the same problem, not considerations added after a strategy has already been developed.

The objective is to build and operate the entire market lifecycle within one coherent architecture, from observing market events to acting on them.

### ISOMORPH's Render Engine

The operator-facing side of ISOMORPH is built around an from scratch Engine, a native C++26/Vulkan trading terminal connected directly to the HotSpine market-data pipeline.

It turns live market data into an interactive workspace for market observation, microstructure analysis, and trading operations. Full-depth order book views, DOM surfaces, liquidity heatmaps, depth charts, footprint analysis, volume profiles, TPO, time and sales, historical order book views, and chart replay all operate within the same environment.

The terminal also brings together technical analysis, market screening, correlation and options analytics, alerts, order management, position monitoring, and risk assessment. [HIGHLY EXPERIMENTAL Proof of Concepts]

Rendering has its own dedicated engineering: order book geometry batching, adaptive footprint level-of-detail, chart and panel culling, frame pacing, adaptive quality, GPU memory management, and performance instrumentation.

It is not a collection of charts attached to a trading backend. It is the interface through which the underlying market infrastructure becomes observable and usable.

## Principles

**Ownership by construction**

Privacy, trust, and control shouldn't depend on promises. They should be built into the system from the beginning. The components that matter should remain under the control of the people and systems that own them.

**Explicit boundaries**

Every component should know what it owns and what it doesn't. State belongs close to the components responsible for it. Infrastructure should enable systems, not quietly become their authority.

**Evidence over assertion**

Claims need to stand up to testing. Benchmarks need proper controls, reproducible results, and room to prove their own assumptions wrong. Measurements without context are just numbers. When something doesn't work, that belongs in the record too.

**Co-evolution**

Systems and the instruments used to evaluate them evolve together. We don't treat benchmarks as an afterthought. Understanding how something works is part of building it. The benchmark is part of the engine. The engine is part of the benchmark.

**First-principles engineering**

We want to understand the parts that matter. Critical paths should be measurable, understandable, and under our control, not buried under layers of abstraction that nobody can explain when something goes wrong.

## A family of accidents.

These projects don't form one monolithic platform. They don't all share a runtime, a codebase, or a deployment model.

They emerged from different problems, followed different paths, and ended up solving different things.

But they share a refusal: don't surrender ownership just because somebody else has already built a convenient abstraction around the problem.

Some things are worth building yourself.

Independent projects.  
Shared principles.  
No borrowed authority.

**Everyone builds on top. We build what's underneath.**
