# Digital Logic Design Projects (CMPEN 270)

A collection of three combinational and sequential digital hardware systems designed from Boolean specifications, minimized for discrete IC count, captured as schematics, and verified on breadboard hardware at Penn State University (Fall 2026). All extra-credit hardware extensions were implemented and exhaustively verified.

## Project Overview

| Folder | Project | Core Hardware & Concepts | Verification Scope |
| :--- | :--- | :--- | :--- |
| [`01-combinational-logic-controller`](./01-combinational-logic-controller) | 4-Input Dual-Form Logic Controller | Truth tables, K-map minimization, dual minimal SOP & POS hardware builds | Exhaustive 16-state test (`0000`–`1111`) on both circuits |
| [`02-decoder-routing-logic`](./02-decoder-routing-logic) | 4-Input 3:8 Decoder Routing & Override Circuit | Active-low 3:8 decoder minterm synthesis, 6 complementary dual-rail outputs, global enable/override gating | Sequential 16-state test (`0000`–`1111`) |
| [`03-fsm-traffic-light-controller`](./03-fsm-traffic-light-controller) | 8-State Synchronous FSM Traffic Controller | Synchronous sequential design (`[JK / D]` flip-flops), state-transition & excitation tables | Full 8-state cycle for both `x = 0` and `x = 1` |

---

### 1. 4-Input Dual-Form Combinational Logic Controller
* **Objective:** Implement a 4-input Boolean decision circuit (`IN3`–`IN0`) enforcing multi-variable combinational constraints with a single active-high validity output.
* **Design & Implementation:** Derived the 16-row truth table, minimized both Sum-of-Products (SOP) and Product-of-Sums (POS) canonical forms, and built **both** independent schematics on breadboard hardware minimized for discrete IC count.
* **Verification:** Hardware-tested both the SOP and POS prototypes across all 16 binary input combinations (`0000`–`1111`) to confirm identical Boolean equivalence against the truth table.

### 2. 4-Input 3:8 Decoder Routing & Global Override Circuit
* **Objective:** Route 3-bit encoded logistics conditions (`P, Q, R`) across three independent hubs—generating 6 outputs (accept/reject complementary pairs per hub)—gated by a 4th global override input (`T` / `IN3`).
* **Design & Implementation:** Synthesized hub logic functions using an active-low (non-1-hot) 3:8 decoder paired with external logic gates to drive all 6 complementary LED outputs, integrating global enable logic that forces all three hubs to a rejected state (`0` standard / `1` complement) whenever `T = 0`.
* **Verification:** Verified sequentially in binary order across all 16 input combinations (`TPQR = 0000` to `1111`) on breadboard hardware.

### 3. 8-State Synchronous FSM Traffic Light Controller
* **Objective:** Design a single synchronous sequential state machine controlling a main-avenue intersection with side-street vehicle preemption (`x` sensor input) and 4 outputs (clock indicator + 3-bit binary state).
* **State Timing & Logic:**
  * **Default Cycle (`x = 0`):** Loops `Red` (States `0–1`, 25%) → `Green` (States `2–6`, 62.5%) → `Yellow` (State `7`, 12.5%).
  * **Vehicle Preemption (`x = 1`):** Immediately transitions any `Green` state (`2–6`) to `Yellow` (`7`) while preserving normal `Yellow` and `Red` durations and guaranteeing `Green` is never skipped.
* **Design & Implementation:** Constructed state-transition and `[JK / D]` flip-flop excitation tables, minimized next-state combinational logic, and wired the clocked prototype on a breadboard.
* **Verification:** Validated autonomous cycling at `x = 0` and preemption behavior at `x = 1` across all 8 states.

## Tools & Hardware
* **Hardware:** Digital Evaluation Board, 74xx-series TTL/CMOS Logic ICs, 3:8 Active-Low Decoder, `[JK / D]` Flip-Flops, Breadboards & Discrete Components
* **Methods:** Boolean Algebra, Karnaugh Maps (SOP/POS Equivalence), Minterm Synthesis, Global Enable Gating, Synchronous FSM Design

---
*Copyright © 2026 Matthew Bochner. Published strictly for portfolio and recruitment purposes; no license is granted for reuse or academic coursework submission.*