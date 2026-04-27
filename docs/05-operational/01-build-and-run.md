# Part 5 §1 — Build and Run

**Status:** 🟥 Skeleton

## Purpose

Get a working dev environment. New contributor goes from clean checkout to running modded Minecraft client and dedicated server.

## Content outline

1. **Prerequisites.** JDK 17, IntelliJ IDEA Community or Ultimate, Git.
2. **Repo layout.** *(TBD when repo is created)*
3. **Initial setup.** Clone, run `./gradlew genIntellijRuns`, import into IntelliJ.
4. **Run configurations.** `runClient`, `runServer`, `runData`. Hot-reload limitations.
5. **Mixin debugging.** `-Dmixin.debug=true`, mixin export directory, common pitfalls.
6. **Multiplayer dev loop.** Running client + dedicated server locally for testing client-server sync.
7. **Logging.** Enabling debug logging for `gait` package.

## Open questions

- Forge MDK 47.x with which exact patch version?
- Parchment mappings or default Searge?
