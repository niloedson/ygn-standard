# RFC 0002: YGN Combo Block Specification & Universal Zero-Delimiter LIFO Stack Protocol

* **RFC Number:** 0002
* **Title:** YGN Combo Block Specification & Universal Zero-Delimiter LIFO Stack Protocol
* **Author(s):** Nilo Edson (Haunted Labs) & Yu-Gi-Oh! Open Tooling Working Group
* **Status:** Proposed / Draft
* **Type:** Standards Track (Ecosystem Protocol)
* **Created:** 2026-12-05
* **Updates:** RFC 0001 (Core YGN Grammar & Notation)
* **Target Audience:** Simulator Developers (Dueling Book, Project Ignis EDOPro, YGO Omega), Web Platforms (YGOPRODeck, Yu-Gi-Oh! Meta), Theory Crafters, AI Agents (`ygo-notary`, `ygo-sim-core`, `ygo-judge`), and Visual Toolmakers (Canvas/GIF Replay Engines)

---

## 1. Summary

This RFC establishes the **YGN Combo Block Protocol**: an open, deterministic, human-readable, and machine-executable algebraic standard for documenting, sharing, verifying, and visually replaying competitive Yu-Gi-Oh! combo lines.

Additionally, this RFC formalizes the **Universal Zero-Delimiter LIFO Stack Standard**, eliminating all outer enclosing brackets (`[...]`, `[Chain:`) and turnaround delimiters (`//`) from multi-link chain sequences. Under this standard:
1. **Isolated Chain Link 1 ($N=1$):** Formatted with $R_1$ placed directly beneath $C_1$ at identical base indentation.
2. **Multi-Link Chains ($N \ge 2$):** Formatted using **nested tab indentation** where each declared Chain Link indents an additional tab depth ($C_1 \to C_2 \to C_3$), and resolutions unwind in reverse LIFO order ($R_n \to \dots \to R_1$) matching the exact indentation depth of their corresponding activation ($C_k$).
3. **Verbatim Card Names:** In Combo Blocks, actions employ verbatim card names directly (`[Card Name]`), eliminating `#number` alias noise to maximize human readability on community forums.

---

## 2. Motivation

### 2.1. The Combo Sharing Crisis
For over two decades, competitive Yu-Gi-Oh! combo theory has suffered from a painful format dilemma:
1. **Unstructured Forum Posts (Reddit, Discord, YGOPRODeck):** Casual bullet points omit critical column geometry, Link arrow orientations, chain blocking priorities, and remaining cards in hand.
2. **Video & Screen Recordings (YouTube, Twitter/X):** High bandwidth, non-searchable by text, impossible to copy-paste into simulators, and requiring manual video scrubbing.
3. **Lack of Simulation Parity:** Traditional combo guides cannot be ingested by deterministic search engines (`ygo-sim-core`) or audited by rules engines (`ygo-judge`).

### 2.2. The Case for Zero-Delimiter Nested Stacks
RFC 0001 previously represented chains with enclosing brackets and turnaround dividers:
`[C1: Activation1, C2: Activation2 // R2: Resolution2, R1: Resolution1]`

While functional, this inline syntax becomes unreadable on mobile screens when modeling simultaneous triggers (SEGOC) or nested quick-effects. By leveraging **nested tab indentation**, matching activation-resolution depth ($C_k$ and $R_k$) renders arbitrary delimiters (`[...]`, `//`) completely redundant.

---

## 3. Detailed Design

### 3.1. Document Architecture
A standardized `.ygn` combo block consists of four distinct declarative sections:

```text
+-------------------------------------------------------------+
|                      YGN COMBO BLOCK                        |
|                                                             |
|   1. METADATA HEADER TAGS                                   |
|      [Combo "..."] [Archetype "..."] [Author "..."]         |
|      [Requirement "..."] [Endboard "..."] [Nibiru_Safe ...] |
|                                                             |
|   2. @REQ: STARTING RESOURCE PREREQUISITES                  |
|      Declares starting hand, grave, or field state.         |
|                                                             |
|   3. @COMBO: STEP-BY-STEP ALGEBRAIC SEQUENCE                |
|      Numbered procedural actions with zero-delimiter chains.|
|                                                             |
|   4. @YBN_END: TERMINAL 14-ZONE BOARD SNAPSHOT              |
|      Single-line FEN-like serialization of final board.     |
+-------------------------------------------------------------+
```

### 3.2. Universal Zero-Delimiter Chain Specification

#### Rule 1: Isolated Chain Link 1 ($N = 1$)
When an effect activates and resolves without chained responses, $R_1$ sits directly below $C_1$ at identical indentation:

```ygn
1. A(H)[CardName]>FS
   C1: A(FS)[CardName]
   R1: +H[SearchTarget]<D
```

#### Rule 2: Multi-Link Chains ($N \ge 2$, Nested Tab Depth)
Each added Chain Link adds one indentation level ($C_1 \to C_2 \to C_3$). Resolutions unwind in reverse LIFO order matching the exact indentation depth of $C_k$:

```ygn
C1: Activation1
     C2: Activation2
     R2: Resolution2
R1: Resolution1
```

For 3-Link Chains ($C_1 \to C_2 \to C_3$):
```ygn
C1: Activation1
     C2: Activation2
          C3: Activation3
          R3: Resolution3
     R2: Resolution2
R1: Resolution1
```

### 3.3. Verbatim Card Names vs. Match Aliases
* **Multi-Game Match Transcripts (RFC 0001):** Retains `#1..#40` aliases to achieve 90%+ token compression across long competitive tournament matches.
* **Combo Blocks (RFC 0002):** Uses **verbatim card names directly inside brackets `[Card Name]`**, stripping alias `#numbers` to ensure immediate clarity for community sharing.

---

## 4. Canonical Reference Example

### R.B. (Revol-Bots) 1-Card Funk Dock Standard Playline

```ygn
[Combo "R.B. 1-Card Funk Dock Standard Playline"]
[Archetype "R.B. (Revol-Bots)"]
[Author "nedsonbr"]
[Format "TCG Advanced"]
[Requirement "1x R.B. Funk Dock (+ 4 non-engine cards)"]
[Summons_Count 8]
[Special_Summons_To_Fifth 4]
[Nibiru_Vulnerability "Resilient (Hand-rip on Step 5 reveals Nibiru before 5th summon)"]
[Endboard "Shepherd's Crook + Ga10 Cutter + Next Phase + Funk Dock + Stage Landing in Hand"]

@REQ:
  H[R.B. Funk Dock]

@COMBO:
  -- Step 1: Activate Field Spell to search Stage Landing
  1. A(H)[R.B. Funk Dock]>FS
     C1: A(FS)[R.B. Funk Dock]
     R1: +H[R.B. Stage Landing]<D

  -- Step 2: Activate Stage Landing to summon Brute Blues from Extra Deck into Right EMZ
  2. A(H)[R.B. Stage Landing]>S3
     C1: A(S3)[R.B. Stage Landing]
     R1: S[R.B. The Brute Blues](atk)>ER<ED, [R.B. Stage Landing]>GY

  -- Step 3: Brute Blues on-field effect searches second Stage Landing
  3. C1: A(ER)[R.B. The Brute Blues]
     R1: +H[R.B. Stage Landing]<D

  -- Step 4: Activate second Stage Landing to summon Lambda Cannon to Brute Blues arrow (M4)
  4. A(H)[R.B. Stage Landing]>S3
     C1: A(S3)[R.B. Stage Landing]
     R1: S[R.B. Lambda Cannon](def)>M4<D, [R.B. Stage Landing]>GY

  -- Step 5: Lambda Cannon self-destructs to reveal opponent's hand & force summon
  5. C1: A(M4)[R.B. Lambda Cannon] ~[R.B. Lambda Cannon:M4]>GY
     R1: %reveal(o.H), %rip(o.H)>o.GY, S[Token](def)>o.M1

  -- Step 6: Funk Dock triggers upon on-field R.B. leaving by card effect
  6. C1: A(FS)[R.B. Funk Dock]
     R1: S[R.B. Lambda Blade](def)>M4<D

  -- Step 7: Lambda Blade on-summon sends Ga10 Cutter from Deck to GY
  7. C1: A(M4)[R.B. Lambda Blade]
     R1: >GY[R.B. Ga10 Cutter]<D

  -- Step 8: Link Summon VALCan Booster using Brute Blues (ER) + Lambda Blade (M4)
  8. L[R.B. The Brute Blues:ER + R.B. Lambda Blade:M4]>ER[R.B. VALCan Booster](atk)<ED

  -- Step 9: VALCan Booster on-summon searches third Stage Landing
  9. C1: A(ER)[R.B. VALCan Booster]
     R1: +H[R.B. Stage Landing]<D

  -- Step 10: VALCan Booster ignition effect revives Lambda Cannon from GY
  10. C1: A(ER)[R.B. VALCan Booster]
      R1: S[R.B. Lambda Cannon](def)>M4<GY

  -- Step 11: Lambda Cannon on-summon retrieves Ga10 Cutter from GY to Hand
  11. C1: A(M4)[R.B. Lambda Cannon]
      R1: +H[R.B. Ga10 Cutter]<GY

  -- Step 12: Link Summon Shepherd's Crook using VALCan Booster (ER) + Lambda Cannon (M4)
  12. L[R.B. VALCan Booster:ER + R.B. Lambda Cannon:M4]>ER[R.B. Shepherd's Crook](atk)<ED

  -- Step 13: Inherent Special Summon Ga10 Cutter from Hand under Shepherd's Crook arrow (M4)
  13. S[R.B. Ga10 Cutter](atk)>M4<H

  -- Step 14: Shepherd's Crook sets Counter Trap Next Phase directly from Deck
  14. C1: A(ER)[R.B. Shepherd's Crook]
      R1: #S[R.B. Next Phase]>S3<D

@YBN_END:
  YBN: P1/M1/8000:8000/ER:ShepherdsCrook^,M4:Ga10Cutter^,FS:FunkDock,S3:NextPhase#s/o.M1:Tokenv/H:5|GY:5|BX:0
```

---

## 5. Specification Diff Matrix (Differences from RFC 0001)

RFC 0002 formalizes an evolution of RFC 0001 to resolve specific ergonomics issues when writing and sharing combo theory. Below is the normative diff matrix between both specifications:

| Dimension | RFC 0001 (Core Match Standard) | RFC 0002 (Combo Block & Zero-Delimiter Protocol) | Rationale for Difference |
| :--- | :--- | :--- | :--- |
| **Document Target** | Multi-turn, multi-game tournament match transcripts (`[Round "Game 1"]`, `T1..TN`, `@DP..@EP`). | Standalone, single-turn procedural combo lines (`[Combo "..."]`, `@REQ`, `@COMBO`, `@YBN_END`). | Focuses on combo sharing, forum discussion, and visual replay generation. |
| **Isolated CL1 Syntax** | `[C1: Activation // R1: Resolution]` (Inline with brackets and `//` divider). | `C1: Activation \n R1: Resolution` ($R_1$ placed directly beneath $C_1$ at identical indentation; no brackets, no `//`). | Eliminates syntax noise while preserving vertical rhythm. |
| **Multi-Link Chain Syntax ($N \ge 2$)** | `[C1: Act1, C2: Act2 // R2: Res2, R1: Res1]` (Single-line bracketed stack). | Nested tab indentation ($C_1 \to C_2 \to C_3$, $R_3 \to R_2 \to R_1$). $R_k$ directly beneath $C_k$ at matching tab depth. No brackets, no `//`. | Eliminates mobile horizontal scrolling fatigue; naturally mirrors the LIFO pushdown execution stack. |
| **Card Identification** | Mandatory Deck-Scoped Aliases (`#1..#40`, `#e1..#e15`, `#o1..#o40`). | **Verbatim Card Names directly inside brackets `[Card Name]`** (e.g. `[R.B. Funk Dock]`). | Maximizes immediate human visibility for forum sharing; avoids cross-referencing alias registries for short combos. |
| **Turnaround Operator (`//`)** | Mandatory delimiter separating activations from resolutions. | **Completely Eliminated**. The switch from increasing $C_k$ to reverse $R_k$ and indentation symmetry defines the stack transition. | Simplifies grammar and removes visual clutter. |
| **Backward Compatibility** | RFC 0001 is the baseline standard. | **100% Backward-Compatible Reader**. Parsers must accept RFC 0001 inline chains as a legacy format, while emitting RFC 0002 zero-delimiter stacks by default. | Zero fragmentation across legacy match archives. |

---

## 6. Prior Art & Alternatives Considered

1. **Inline Bracketed Chains (`[C1: ... // R1: ...]`)**:
   Rejected for multi-link sequences due to excessive horizontal scanning fatigue on mobile forum layouts and Discord chat.
2. **Markdown Unordered Lists (`- Step 1: Normal Summon...`)**:
   Rejected because plain prose lacks mathematical precision, zone coordinates, and cannot be parsed deterministically by simulators (`ygo-sim-core`).
3. **Screen-Recorded Videos (`.mp4`)**:
   Rejected as high-bandwidth, opaque binary assets with zero copy-paste utility.

---

## 7. Multi-Tool Ecosystem Adoption

* **`ygo-notary`**: Official notary skill incorporates RFC 0002 grammar rules as default.
* **`ygo-sim-core`**: Directly loads `@REQ` and executes `@COMBO` steps to verify mathematical legality and resource valuations ($V(\text{YBN})$).
* **`ygo-judge`**: Audits combo lines against verbatim PSCT from `ygoprodeck-mcp` (e.g. verifying that non-Link monsters like `Ga10 Cutter` are evaluated as **Linked**, never "Co-Linked").
* **Headless Visual Generator**: Converts intermediate `@COMBO` state transitions into lightweight animated looping GIFs (~300KB).
