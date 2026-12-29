# Graph Report - proyecto-plantilla  (2026-12-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 94 nodes · 91 edges · 10 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `937c585d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9

## God Nodes (most connected - your core abstractions)
1. `steps` - 9 edges
2. `steps` - 7 edges
3. `with` - 7 edges
4. `mode` - 6 edges
5. `steps` - 6 edges
6. `with` - 6 edges
7. `url` - 5 edges
8. `env` - 5 edges
9. `on` - 4 edges
10. `concurrency` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (10 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.13
Nodes (14): runs-on, concurrency, cancel-in-progress, group, jobs, build-graph, name, on (+6 more)

### Community 1 - "Community 1"
Cohesion: 0.14
Nodes (14): mode, url, default, description, options, required, type, on (+6 more)

### Community 2 - "Community 2"
Cohesion: 0.20
Nodes (10): steps, AR_MODE, AR_URL, GH_TOKEN, PYTHONUTF8, env, if, name (+2 more)

### Community 3 - "Community 3"
Cohesion: 0.20
Nodes (9): concurrency, cancel-in-progress, group, jobs, scan-skills, name, permissions, contents (+1 more)

### Community 4 - "Community 4"
Cohesion: 0.22
Nodes (9): steps, PYTHONUTF8, env, name, run, uses, with, fetch-depth (+1 more)

### Community 5 - "Community 5"
Cohesion: 0.22
Nodes (9): PYTHONUTF8, steps, continue-on-error, env, id, if, name, run (+1 more)

### Community 6 - "Community 6"
Cohesion: 0.29
Nodes (6): runs-on, jobs, agent-reach, name, permissions, contents

### Community 7 - "Community 7"
Cohesion: 0.29
Nodes (7): on, pull_request, push, workflow_dispatch, paths, branches, paths

### Community 8 - "Community 8"
Cohesion: 0.29
Nodes (7): with, fetch-depth, if-no-files-found, name, path, python-version, retention-days

### Community 9 - "Community 9"
Cohesion: 0.33
Nodes (6): with, if-no-files-found, name, path, python-version, retention-days

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `steps` connect `Community 2` to `Community 6`, `Community 9`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.13333333333333333 - nodes in this community are weakly interconnected._
- **Why does `agent-reach` connect `Community 6` to `Community 2`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Why does `steps` connect `Community 5` to `Community 3`, `Community 8`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._