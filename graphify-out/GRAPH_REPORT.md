# Graph Report - proyecto-plantilla  (2026-12-26)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 24 nodes · 23 edges · 4 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `b82ce8f5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3

## God Nodes (most connected - your core abstractions)
1. `steps` - 6 edges
2. `with` - 3 edges
3. `concurrency` - 3 edges
4. `on` - 3 edges
5. `push` - 3 edges
6. `build-graph` - 3 edges
7. `env` - 2 edges
8. `permissions` - 2 edges
9. `jobs` - 2 edges
10. `PYTHONUTF8` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (4 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.22
Nodes (9): steps, PYTHONUTF8, env, name, run, uses, with, fetch-depth (+1 more)

### Community 1 - "Community 1"
Cohesion: 0.29
Nodes (6): concurrency, cancel-in-progress, group, name, permissions, contents

### Community 2 - "Community 2"
Cohesion: 0.40
Nodes (5): on, push, workflow_dispatch, branches, paths-ignore

### Community 3 - "Community 3"
Cohesion: 0.67
Nodes (3): runs-on, jobs, build-graph

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `steps` connect `Community 0` to `Community 3`?**
  _High betweenness centrality (0.569) - this node is a cross-community bridge._
- **Why does `build-graph` connect `Community 3` to `Community 0`?**
  _High betweenness centrality (0.549) - this node is a cross-community bridge._
- **Why does `jobs` connect `Community 3` to `Community 1`?**
  _High betweenness centrality (0.522) - this node is a cross-community bridge._