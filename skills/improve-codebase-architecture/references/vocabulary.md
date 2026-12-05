# Vocabulary

Use these words exactly, in the report, in replies and in prompts to explorers. The same word every time is what lets the next agent find the idea.

## Words

**Module**. Anything with an interface and an implementation, at any size: a function, a class, a package, or a slice that spans client, server and agentic-api. Don't say unit, component or service.

**Interface**. Everything a caller must know to use the module correctly: the types, and also its rules, the order calls must come in, how it fails, what config it needs, and how slow it is. Don't say API or signature. Those cover only the types.

**Implementation**. The code inside a module.

**Depth**. How much behavior a caller or test gets for each thing it has to learn about the interface. A module is **deep** when a lot of behavior sits behind a small interface, and **shallow** when the interface is nearly as large as what it hides.

**Seam**. The place where a module's interface lives, where you can change behavior without editing the callers. Where the seam goes is its own decision. Don't say boundary.

**Adapter**. A concrete thing that fills an interface at a seam: the Postgres repository, the in-memory fake, the Composio client.

**Leverage**. What callers get from depth: one implementation that pays back across every caller and every test.

**Locality**. What maintainers get from depth: changes, bugs and tests land in one place instead of across the callers.

## Rules

- **Depth belongs to the interface.** A deep module can be built from small parts inside. They just aren't part of its interface. Its own tests may use those internal seams.
- **The deletion test.** Imagine deleting the module. If its complexity would spread across its callers, it earns its place. If the complexity would only move one level up, it was a pass-through.
- **The interface is the test surface.** Callers and tests cross the same seam. A test that has to reach past the interface means the module is the wrong shape.
- **One adapter is a guess at a seam. Two adapters make it real.** Don't add a seam unless something on the other side of it varies, usually production and test.

## Dependency categories

Name the category for each candidate. It decides how the deep module gets tested.

1. **In process.** Pure logic and in-memory state, no I/O. Merge the modules and test the new interface directly. No adapter.
2. **Local stand-in.** A dependency with a local stand-in that runs in the test suite, such as a test Postgres. The seam stays inside the module.
3. **Ours, across a network.** Our own code in another process, such as server calling agentic-api. Put a port at the seam, with a network adapter in production and an in-memory adapter in tests.
4. **Third party.** A service we don't run, such as Composio, an MCP server or a model provider. The module takes it as a port, and tests pass a fake.

## Tests after deepening

- Write the new tests at the deep module's interface. They check what a caller sees, not internal state.
- Delete the old tests on the shallow modules once the new ones cover them. Keeping both doubles the cost of every change.
- A test that breaks on a refactor that keeps the behavior was testing past the interface.
