# Nodren

**Distributed computing, built for performance.**

Nodren is a distributed compute platform that executes supported workloads across multiple machines using capacity-aware scheduling and adaptive workload distribution.

## Current Version

**v0.1.0-pre.1**

> ⚠️ Nodren is currently a pre-release. APIs and features may change.

## Quick Start

1. Download the latest release.
2. Start the Controller.
3. Start one or more workers.
4. Connect the CLI or desktop UI.
5. Submit a supported workload.

## Architecture

```text
                 ┌─────────────────┐
                 │     Nodren      │
                 │   Controller    │
                 └────────┬────────┘
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
         Worker A      Worker B      Worker C
             │            │            │
             └────────────┼────────────┘
                          ▼
                   Native Core
