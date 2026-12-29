# Graph Report - proyecto-plantilla  (2026-12-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 91 nodes · 88 edges · 11 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `b9cfe7aa`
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
- Community 10

## God Nodes (most connected - your core abstractions)
1. `steps` - 7 edges
2. `steps` - 7 edges
3. `with` - 7 edges
4. `steps` - 6 edges
5. `mode` - 6 edges
6. `with` - 6 edges
7. `url` - 5 edges
8. `env` - 4 edges
9. `on` - 4 edges
10. `inputs` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (11 total, 0 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.17
Nodes (11): url, name, on, workflow_dispatch, permissions, contents, default, description (+3 more)

### Community 1 - "Community 1"
Cohesion: 0.17
Nodes (12): runs-on, steps, AR_MODE, AR_URL, PYTHONUTF8, jobs, agent-reach, env (+4 more)

### Community 2 - "Community 2"
Cohesion: 0.20
Nodes (9): runs-on, concurrency, cancel-in-progress, group, jobs, build-graph, name, permissions (+1 more)

### Community 3 - "Community 3"
Cohesion: 0.20
Nodes (9): concurrency, cancel-in-progress, group, jobs, scan-skills, name, permissions, contents (+1 more)

### Community 4 - "Community 4"
Cohesion: 0.22
Nodes (9): steps, PYTHONUTF8, env, name, run, uses, with, fetch-depth (+1 more)

### Community 5 - "Community 5"
Cohesion: 0.29
Nodes (7): PYTHONUTF8, steps, env, if, name, run, uses

### Community 6 - "Community 6"
Cohesion: 0.29
Nodes (7): on, pull_request, push, workflow_dispatch, paths, branches, paths

### Community 7 - "Community 7"
Cohesion: 0.29
Nodes (7): with, fetch-depth, if-no-files-found, name, path, python-version, retention-days

### Community 8 - "Community 8"
Cohesion: 0.33
Nodes (6): mode, default, description, options, required, type

### Community 9 - "Community 9"
Cohesion: 0.33
Nodes (6): with, if-no-files-found, name, path, python-version, retention-days

### Community 10 - "Community 10"
Cohesion: 0.40
Nodes (5): on, push, workflow_dispatch, branches, paths-ignore

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `steps` connect `Community 1` to `Community 9`?**
  _High betweenness centrality (0.091) - this node is a cross-community bridge._
- **Why does `jobs` connect `Community 1` to `Community 0`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._