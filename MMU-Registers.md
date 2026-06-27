# MMU Registers

This page documents the currently implemented **Memory Management Unit (MMU)** register block for the Soft MMU for 68K Systems project.

It describes the **implemented repo state**, not a hypothetical complete future register model.

## Purpose

The register block provides the software-visible configuration and status state needed by the current first-pass Memory Management Unit implementation.

At present, the implemented register set includes:

- **Current Root Pointer (CRP)**
- **Supervisor Root Pointer (SRP)**
- **Translation Control (TC)**
- **Transparent Translation 0 (TT0)**
- **Transparent Translation 1 (TT1)**
- **MMU Status Register (MMUSR)**

The repo README identifies this as the implemented `P1 / P1b` register-block packet. :contentReference[oaicite:30]{index=30}

## Where implemented in repo

The register block is implemented in:

- `rtl/core/mmu_regs.v`

It is instantiated and consumed by:

- `rtl/core/mmu_top.v`

It is configured by the current Basys 3 smoke-demo harness in:

- `fpga/basys3/tops/top_mmu_demo.v` :contentReference[oaicite:31]{index=31} :contentReference[oaicite:32]{index=32} :contentReference[oaicite:33]{index=33}

## Register access model

The current register block exposes a simple read/write interface with:

- write enable
- read enable
- register address
- 32-bit write data
- 32-bit read data

Internally, the register block stores:

- `crp`
- `srp`
- `tc`
- `tt0`
- `tt1`
- `mmusr`

The module uses an **active-low synchronous reset**, which means reset is sampled on the active clock edge rather than acting asynchronously. This is an important implementation detail because it defines how the register block enters its deterministic post-reset state. :contentReference[oaicite:34]{index=34}

## Register address map

The current word-offset address map is:

- `0x0` = **Current Root Pointer (CRP)**
- `0x1` = **Supervisor Root Pointer (SRP)**
- `0x2` = **Translation Control (TC)**
- `0x3` = **Transparent Translation 0 (TT0)**
- `0x4` = **Transparent Translation 1 (TT1)**
- `0x5` = **MMU Status Register (MMUSR)**

These offsets are defined directly in `rtl/core/mmu_regs.v`. :contentReference[oaicite:35]{index=35}

## Reset policy

The current reset policy is intentionally simple.

On reset:

- **Current Root Pointer (CRP)** resets to zero
- **Supervisor Root Pointer (SRP)** resets to zero
- **Translation Control (TC)** resets to zero
- **Transparent Translation 0 (TT0)** resets to zero
- **Transparent Translation 1 (TT1)** resets to zero
- **MMU Status Register (MMUSR)** resets to zero

The code comments call out an especially important meaning for the **Translation Control (TC)** reset value: resetting **Translation Control (TC)** to zero disables translation immediately after reset in the current first-pass model. That gives the design a deterministic and conservative power-on state. :contentReference[oaicite:36]{index=36}

## Register descriptions

## Current Root Pointer (CRP)

The **Current Root Pointer (CRP)** holds the base address of the root translation structure used by the current translation path.

In architectural terms, it is the starting address from which page-table walking begins. In the current implementation, `mmu_top` passes the **Current Root Pointer (CRP)** value into the page-table walker as the translation table base. That means the current walker is effectively rooted at **Current Root Pointer (CRP)**. :contentReference[oaicite:37]{index=37} :contentReference[oaicite:38]{index=38}

### Width and storage
The module stores **Current Root Pointer (CRP)** as a `PA_WIDTH`-wide quantity, meaning its size tracks the configured physical-address width. When read back through the 32-bit register read interface, it is zero-extended into the read-data word. :contentReference[oaicite:39]{index=39}

### Current project meaning
In the current repo, **Current Root Pointer (CRP)** is one of the most practically important registers because it directly affects page-table walking and is actively programmed by the Basys 3 demo harness. The demo top writes a specific table-base value during initialization. :contentReference[oaicite:40]{index=40}

---

## Supervisor Root Pointer (SRP)

The **Supervisor Root Pointer (SRP)** is the supervisor-context root-pointer register in the current register set.

In a fuller Motorola-oriented implementation, it would represent the root translation structure to be used for supervisor-context translation behavior. In the current repo, it is present and software-visible, but the currently emphasized integrated datapath is more directly tied to **Current Root Pointer (CRP)** in the walker hookup. :contentReference[oaicite:41]{index=41} :contentReference[oaicite:42]{index=42}

### Width and storage
The module stores **Supervisor Root Pointer (SRP)** as a `PA_WIDTH`-wide quantity and returns it zero-extended on reads. :contentReference[oaicite:43]{index=43}

### Current project meaning
At present, **Supervisor Root Pointer (SRP)** exists as an implemented register and part of the documented register set, even though the most visible first-pass datapath emphasis remains on **Current Root Pointer (CRP)**. The wiki should preserve that distinction.

---

## Translation Control (TC)

The **Translation Control (TC)** register holds the current translation-control image.

In a full Motorola-style design, a translation-control register is used to define important table and address-translation behavior. In the current repo, the register is implemented as a 32-bit software-visible value and is also used by the integration wrapper to derive the table-entry configuration passed into the page-table walker. :contentReference[oaicite:44]{index=44} :contentReference[oaicite:45]{index=45}

### Width and storage
The module stores **Translation Control (TC)** as a 32-bit register. :contentReference[oaicite:46]{index=46}

### Reset meaning
The code comments explicitly say that **Translation Control (TC)** reset equals zero so that translation is disabled immediately after reset in the current first-pass implementation. This is important because it defines the safe startup behavior of the integrated design. :contentReference[oaicite:47]{index=47}

### Current project meaning
The Basys 3 smoke-demo harness writes a specific demo value into **Translation Control (TC)** during initialization. That makes **Translation Control (TC)** a live part of the current hardware-facing demonstration flow, not just a placeholder control register. :contentReference[oaicite:48]{index=48}

---

## Transparent Translation 0 (TT0)

**Transparent Translation 0 (TT0)** is the first of the two implemented transparent-translation register images.

The project uses **Transparent Translation 0 (TT0)** as part of a narrow first-pass transparent-translation subset. According to the design documentation, the current subset interprets:

- a logical-address high-byte base
- a logical-address high-byte mask
- an enable bit
- a supervisor-match bit
- a user-match bit
- a program-space match bit
- a data-space match bit

A transparent-translation match allows the current integration wrapper to bypass page-table translation and produce an identity-style physical address. The repo explicitly warns that this is a first-pass subset, not full Motorola transparent-translation support. :contentReference[oaicite:49]{index=49} :contentReference[oaicite:50]{index=50}

### Width and storage
The module stores **Transparent Translation 0 (TT0)** as a 32-bit register. :contentReference[oaicite:51]{index=51}

### Current project meaning
The Basys 3 smoke-demo harness writes a demo value into **Transparent Translation 0 (TT0)** on startup and uses it to create the transparent-translation-qualified smoke case described in the repo documentation. :contentReference[oaicite:52]{index=52} :contentReference[oaicite:53]{index=53}

---

## Transparent Translation 1 (TT1)

**Transparent Translation 1 (TT1)** is the second of the two implemented transparent-translation register images.

Architecturally, it exists alongside **Transparent Translation 0 (TT0)** and is checked by the same top-level transparent-translation qualification logic. Like **Transparent Translation 0 (TT0)**, it is currently part of the repo’s first-pass subset rather than a complete Motorola legality implementation. :contentReference[oaicite:54]{index=54} :contentReference[oaicite:55]{index=55}

### Width and storage
The module stores **Transparent Translation 1 (TT1)** as a 32-bit register. :contentReference[oaicite:56]{index=56}

### Current project meaning
The Basys 3 smoke-demo harness initializes **Transparent Translation 1 (TT1)** as zero in the current demo flow, which makes it present but not actively used as the demonstration case driver. :contentReference[oaicite:57]{index=57}

---

## MMU Status Register (MMUSR)

The **MMU Status Register (MMUSR)** is the current software-visible status image in the register block.

This is one of the most important places where the wiki must be precise. The repo docs and code both make clear that the current **MMU Status Register (MMUSR)** implementation is a first-pass software-visible model rather than a fully synthesized Motorola architectural result register. The code comments explicitly describe it as a local model retained until dedicated hardware result producers are wired in. :contentReference[oaicite:58]{index=58} :contentReference[oaicite:59]{index=59} :contentReference[oaicite:60]{index=60}

### Width and storage
The module stores **MMU Status Register (MMUSR)** as a 16-bit quantity and returns it in the low half of the 32-bit read-data word. :contentReference[oaicite:61]{index=61}

### Current bit layout
The current code comments describe the visible status layout as:

- bit 15 = bus error
- bit 14 = limit violation
- bit 13 = supervisor violation
- bit 12 = access-level violation
- bit 11 = write-protect violation
- bit 10 = invalid descriptor or page
- bit 9  = modified
- bit 8  = reserved in this block
- bit 7  = globally shared
- bits 6:4 = reserved in this block
- bits 3:0 = level number

That layout is important because it shows the current intended software-visible meaning, even though the hardware producers of those meanings are not yet fully integrated. :contentReference[oaicite:62]{index=62}

### Current write policy
The current first-pass write policy allows software to write the visible status-class bits and the low level field, while reserved bits are forced low. This is a deliberate bring-up choice: it lets tests and early software model **MMU Status Register (MMUSR)** state before the fully integrated hardware result producers exist. :contentReference[oaicite:63]{index=63}

### Current project meaning
The current **MMU Status Register (MMUSR)** should be described as:
- implemented
- software-visible
- useful for early bring-up
- not yet architecturally complete

That wording is faithful to both the code and the design docs. :contentReference[oaicite:64]{index=64} :contentReference[oaicite:65]{index=65}

## Integration role of the register block

The register block is not a standalone curiosity. It is central to the current implementation.

`mmu_top.v` instantiates `mmu_regs` and then uses the resulting values to drive:
- page-table walking
- transparent-translation qualification
- software-visible control state

This makes the register block the control-state spine of the current Memory Management Unit architecture. :contentReference[oaicite:66]{index=66}

## Basys 3 demo configuration

The current Basys 3 smoke-demo harness explicitly programs the register block after reset.

The demo top writes:
- **Current Root Pointer (CRP)**
- **Translation Control (TC)**
- **Transparent Translation 0 (TT0)**
- **Transparent Translation 1 (TT1)**

during its startup sequence.

That is important because it demonstrates that the register block is not only unit-test material; it is also part of the current hardware proof path. :contentReference[oaicite:67]{index=67}

## Current limitations

The register block should be understood within the current repo boundaries:

- The implemented register names are real and live in the repo.
- The current **MMU Status Register (MMUSR)** image is first-pass only.
- The current **Transparent Translation 0 (TT0)** and **Transparent Translation 1 (TT1)** semantics are only a narrow subset.
- The register block exists inside a larger architecture that is still intentionally incomplete in several Motorola-compatible areas.

Those caveats should remain attached to this page to prevent readers from assuming greater architectural completeness than the repo currently claims. :contentReference[oaicite:68]{index=68} :contentReference[oaicite:69]{index=69}

## Related pages

- [[Glossary]]
- [[Architecture-Overview]]
- [[Function-Codes-and-Access-Classification]]
- [[Control-Operations-(PTEST-PLOAD-PFLUSH)]]
- [[FPGA-Demo-and-Basys-3-Bring-Up]]