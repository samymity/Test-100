# Archify prompt template (generic, any code flow)

Fill in the `< >` parts. No internal names needed: Archify reads the code.

## Full template

```
Read the code first, then draw.

GOAL: Explain the flow from <ENTRY: class.method> to <EXIT: final call/result>
AUDIENCE: <PR reviewers / new team member / myself>
SCOPE: only classes on this path. Max ~14 nodes. Skip logging, DTOs, getters.

Make these diagrams:
1. SEQUENCE diagram
   - Lanes by THREAD: [Request thread] [Async boundary] [Worker thread] [External]
     (merge or drop lanes the code doesn't have)
   - Real method names on every arrow. Sync = solid, async = dashed, return = dotted.
   - LOOP fragment for any retry/loop (show max tries + which errors retry).
   - ALT fragment for every branch (flags, if/else, token choice).
   - What-ifs as ALT: exception thrown, queue full, all retries fail.
   - Show WHEN the caller gets its response.
2. COMPONENT view
   - Left to right, grouped into the same zones as the lanes.
   - Containers for wrappers (retry, transaction, async executor) with their steps inside.
   - Edges: solid = calls, dashed = async, dotted = wraps/decorates. No crossing lines.

For both:
- Colour nodes Added / Modified / Unchanged in <PR or branch>, with a legend.
- Number the steps. Add a table: step -> file:line.
- Mark anything not confirmed in code as ASSUMPTION.
- List 3 things a reviewer should check (risks, missing error handling, naming).
```

## Short versions

Just the flow:
```
Read the code. Sequence diagram from <ENTRY> to <EXIT>, lanes by thread,
real method names, LOOP for retries, ALT for branches and failures,
step -> file:line table, mark assumptions.
```

Just what changed:
```
Read the diff of <PR/branch>. Component view of only the touched path,
grouped by layer, coloured Added/Modified/Removed, no crossing lines,
max 12 nodes, legend, step -> file:line table.
```

One class (factory/agent model):
```
Read <ClassName>. Draw it as: fields (internal tools vs injected dependencies),
public methods (buttons) with the steps inside each, and arrows to the other
classes it calls. Mark annotations that add a proxy (@Async, @Transactional, AOP).
```

## Tips

1. Start with "Read the code first" so it doesn't guess.
2. Name the diagram type (sequence / component / activity).
3. Always give an entry and an exit.
4. Cap the node count.
5. Ask for step -> file:line and ASSUMPTION marks to catch mistakes.
