# Technomonography — Lore

> This document records established lore for the Technomonography setting. Unsettled details are intentionally left open rather than filled in.

## Calendar and eras

The calendar follows a repeating six-phase cycle, rising from Low Operation to High Operation and then descending:

1. **Low Operation (LO)**
2. **Operation (O)**
3. **Mid Operation (MO)**
4. **High Operation (HO)**
5. **Mid Operation (MO)**
6. **Operation (O)**
7. Then back to **Low Operation (LO)**

The era durations are mathematically derived from the total number of reincarnated lives required before a soul's turn to become a god:

**4^20 = 1,099,511,627,776**

The four named eras use the proportion **8:4:3:1**, respectively. This is a symbolic mathematical relationship; the calendar does not claim to measure the actual time taken by reincarnation or the sifting process. Whenever an era appears in the six-phase cycle, that phase has the duration assigned to that era.

| Era | Proportion | Duration in calendar years |
|---|---:|---:|
| **LO** | 8/16 | 549,755,813,888 |
| **MO** | 4/16 | 274,877,906,944 |
| **O** | 3/16 | 206,158,430,208 |
| **HO** | 1/16 | 68,719,476,736 |
| **Total of the four era values** | **16/16** | **1,099,511,627,776** |

### Calendar counting

The calendar uses a **program counter (PC)** to count phase transitions:

- The PC begins at **0** and never resets.
- Each phase begins with its local year counter at **1**, including when the cycle returns to an era that appeared earlier.
- The PC increments by **1** whenever the calendar transitions to the next phase.
- The phase is determined by **PC mod 6**:
  - 0 = LO
  - 1 = O
  - 2 = MO
  - 3 = HO
  - 4 = MO
  - 5 = O
- After phase 5 (O), the next phase is LO, and the PC continues increasing.

The date format is **PC–ERA–YEAR**. For example, **1–O–1** means the first year of the first Operation phase, at PC value 1.

The setting's previously stated current date is **5021 O**. Its corresponding PC value and fully expanded date are **TBD**, including which occurrence of Operation it refers to.

The Administrator introduced modern processing to humanity in **15 LO**.

## The Administrator and the gods

The Administrator was a human from the **House of Power** who brought modern processing to humanity. The gods regarded processing as divine power, reserved for angels, and opposed humanity's access to it.

As punishment, the gods injected every electron in the universe into the Administrator's body and cast him outside time and space.

Humanity considered this punishment unjust. Priests stopped preaching about the gods, and the gods were eventually forgotten and died through lack of belief.

A god can exist only once: the original gods cannot return. However, a new god can occupy a vacant divine role.

## Souls, reincarnation, and godhood

Souls reincarnate through **4^20 = 1,099,511,627,776 lives** before their turn to become a god.

- Souls retain memories of their previous lives while reincarnating.
- Becoming a god preserves those memories.
- Descending from godhood erases them.

## MAIN

**MAIN** was created by the Administrator after he was cast outside time and space. It is a refuge for good-hearted, selfless, intellectually capable people.

Worshipping the Administrator is **not** a requirement for entry.

Priests disagree about the exact criteria: some argue intellect alone is sufficient, while others believe compassion and selflessness are equally necessary.

## Divine Computations

The faithful believe the Administrator created the **Divine Computations** to keep evil gods out of MAIN and admit those who discover and solve them.

The Computations are only partially available to a soul at any given time. At least half of a soul's reincarnations are believed to be necessary to understand and solve them:

**4^20 / 2 = 549,755,813,888 lives.**

Only one soul is known to have solved the Computations: a physicist who studied them.

### Sifting

When a soul dies, it is brought to MAIN for **sifting**, while its memory is freshest from its flesh.

- If the soul truly solved the Divine Computations, it enters MAIN.
- Otherwise, it continues reincarnating.
- Sifting happens only after death.
- No information can leave MAIN, so those outside cannot verify a solver's arrival or receive confirmation from the soul.

## The Book of Initialization

The planned creation scripture is called the **Book of Initialization**. Its opening line is:

> INIT MAIN, and MAIN was initialized.

The book is intended to parallel a creation narrative, using the language and imagery of initialization and processing.

## Open questions

Details not yet established should remain **TBD**. This includes the current date's PC value and fully expanded notation, which occurrence of Operation the date refers to, unresolved scripture wording, precise theological disagreements, and any further mechanics of divine roles or the Computations.
