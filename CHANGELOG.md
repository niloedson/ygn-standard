# Changelog

All notable changes to the **Yu-Gi-Oh! Game Notation (YGN)** and **Yu-Gi-Oh! Board Notation (YBN)** standards and reference implementations will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.2.0] - 2026-12-05

### Added
* **RFC 0002 (YGN Combo Block Protocol):** Formalized the open algebraic standard for documenting, verifying, and sharing solo combo lines across web forums (Reddit, Discord, YGOPRODeck), simulator engines, and visual replay generators.
* **4-Part Combo Block Template:** Standardized `@REQ` (prerequisite state), `@COMBO` (procedural steps), and `@YBN_END` (terminal 14-zone board snapshot) document sections.
* **Golden Combo Fixture:** Added `fixtures/revol_bots_combo.ygn` capturing the standard 14-step Revol Bots Funk Dock combo line.

### Changed
* **Universal Zero-Delimiter LIFO Stack Protocol:**
  * Eliminated all outer enclosing brackets (`[...]`, `[Chain:`) around chain links.
  * Eliminated the arbitrary turnaround operator (`//`) across all chain links.
  * Standardized isolated Chain Link 1 ($N=1$) with $R_1$ placed directly beneath $C_1$ at identical base indentation.
  * Standardized multi-link chains ($N \ge 2$) with **nested tab indentation** where each declared Chain Link indents an additional tab depth ($C_1 \to C_2 \to C_3$), and resolutions unwind in reverse LIFO order ($R_n \to \dots \to R_1$) matching the exact indentation depth of their corresponding activation ($C_k$).
* **Verbatim Card Names for Combos:** In Combo Blocks, actions now employ verbatim card names directly inside brackets `[Card Name]`, eliminating `#number` alias noise to maximize human readability and forum utility.
* **RFC Registry Update:** Registered RFC 0002 in `rfcs/README.md` and added bidirectional cross-reference links with RFC 0001.

---

## [1.1.0] - 2026-10-13

### Added
* **Best-of-3 Multi-Game Match Partitioning:** Added syntax and parser support for `[Round "Game 1"]`, `[Round "Game 2"]`, and `[Round "Game 3"]` blocks.
* **The Three Visibility Perspectives:** Added `[Visibility "Omniscient"]`, `[Visibility "Pilot_P1"]` / `[Visibility "Pilot_P2"]`, and `[Visibility "Spectator"]` (with `[?]` card masking).
* **Lua YGN Emitter:** Implemented native Lua 5.1/LuaJIT YGN string emitter (`lua/ygn_emitter.lua`) compatible with `ocgcore` and EDOPro.
* **Dueling Book Helper Userscript:** Added browser userscript for 1-click clipboard export of clean YGN logs from Dueling Book matches.

### Fixed
* Fixed LIFO chain resolution stack ordering on simultaneous optional triggers (SEGOC).

---

## [1.0.0] - 2026-10-06

### Added
* **RFC 0001 (Initial Standard):** Core specification establishing Yu-Gi-Oh! Game Notation (YGN) and Yu-Gi-Oh! Board Notation (YBN).
* **Deck-Scoped Alias Registry:** `#1..#40` (Main Deck), `#e1..#e15` (Extra Deck), `#o1..#o40` (Opponent Unknowns) for 90%+ token compression over raw clickstream transcripts.
* **Action Verbs:** `N[...]` (Normal Summon), `S[...]` (Special Summon), `L[...]` (Link Summon), `X[...]` (Xyz Summon), `F[...]` (Fusion Summon), `SYN[...]` (Synchro Summon), `#S[...]` (Set), `A(...)` (Activation), `T(...)` (Trigger), `ATK(...)` (Combat).
* **Reference Parsers:** TypeScript reference converter (`src/converters/duelingbookToYgn.ts`) and AST lexer.
