### Feature

**You own the design, implementation and verification.**

1. Trace the affected subsystem.
2. `architect` for the shape.
3. Write the throughput checkpoint as four todo items. A dimension that genuinely does not apply (single file, no fan-out) keeps its item with `n/a: <reason>` rather than being dropped:
   - **Blocking first steps.** Gates run before fan-out.
   - **Independent workstreams.** Disjoint files, services, or layers parallelize. Shared writes serialize.
   - **Shared mutable state.** Default to splitting the target (the **separate-before-serializing-shared-state** principle skill). Serialize only for real invariants.
   - **Smallest safe decomposition.** If one worker is best, name why.
4. Implement the change directly. Delegate only bounded work that benefits from substantial separate context. If you delegate, specify the files, data shape and success criteria. Review the diff. Verify each affected caller.
5. Verify on the matching surface. "Inconclusive" or wrong-surface is not a pass. Flag it.
6. Verify each small unit before the next. Commit, push and open a PR, per **Opening a PR**, when the requested outcome includes them.

**Reply:** what you built, what you chose and why, the throughput checkpoint, open decisions. Tables for design alternatives.
