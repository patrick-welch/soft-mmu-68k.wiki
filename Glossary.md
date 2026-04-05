# Glossary

This page is the authoritative vocabulary reference for the **Soft MMU for 68K Systems** project.

Its purpose is not just to decode acronyms. Its purpose is to define the system’s concepts precisely enough that a reader can move from terminology to architecture, from architecture to implementation, and from implementation to verification.

## How to use this page

This glossary is designed for three kinds of readers:

- a new reader trying to learn the project from first principles
- a contributor trying to understand how a term is used in this repo
- a reviewer trying to verify whether a term is being used precisely and honestly

If a term is implemented in the repo, the entry should identify where it is currently realized.

## Editorial rules for glossary entries

Each entry should try to include the following when applicable:

### 1. Full term first
Acronyms should be expanded on first use.

For example:
- **MMU (Memory Management Unit)**
- **FC (Function Code)**
- **TLB (Translation Lookaside Buffer)**
- **ATC (Address Translation Cache)**

Definitions should avoid using unexplained acronyms inside the definition itself.

### 2. Definition before shorthand
Each entry should begin with a true definition, not just a synonym or a code reference.

A good entry explains:
- what the term means in computer architecture
- what it means in this project
- what it does **not** mean when the implementation is only partial

### 3. Repo-aware meaning
Many terms in this project have both:
- a historical or Motorola-manual meaning
- and a current repo-specific meaning

When those differ, the entry should say so explicitly.

### 4. Implementation pointer
If the term maps to code, include a short **Where implemented in repo** section.

Examples:
- `rtl/core/mmu_regs.v`
- `rtl/core/mmu_decode.v`
- `rtl/core/perm_check.v`
- `rtl/core/tlb_dm.v`
- `rtl/core/pt_walker.v`
- `rtl/core/flush_ctrl.v`
- `rtl/core/mmu_top.v`

### 5. First-pass honesty
This glossary should be careful not to overstate the current implementation.

Some parts of the repo are intentionally first-pass only, including:
- **Transparent Translation (TT0 / TT1)**
- **MMU Status Register (MMUSR)** result semantics
- **Page Test (PTEST)** behavior
- **Page Load (PLOAD)** behavior
- **Page Flush (PFLUSH)** behavior
- full end-to-end Motorola long-format descriptor use

Where relevant, entries should distinguish between:
- **implemented now**
- **implemented as a first-pass subset**
- **deferred or incomplete**

## Reading recommendation

If you are new to the project, start with these entries first:

- **Soft MMU**
- **MMU (Memory Management Unit)**
- **PMMU (Paged Memory Management Unit)**
- **CRP (Current Root Pointer)**
- **TC (Translation Control)**
- **FC (Function Code)**
- **Transparent Translation**
- **TLB (Translation Lookaside Buffer)**
- **ATC (Address Translation Cache)**
- **Page-table walker**
- **Descriptor**
- **MMUSR (MMU Status Register)**

Then continue to:
- [[Architecture-Overview]]
- [[Function-Codes-and-Access-Classification]]
- [[Descriptor-Formats]]
- [[Translation-Flow]]

## Scope note

This glossary describes the **implemented repo state**.

It is not a glossary of the entire Motorola memory-management architecture in the abstract. It is a glossary for this project’s current implementation and documentation. When a Motorola concept is only partially implemented here, the glossary should say so directly.

## Entry format template

Use this structure when adding or revising entries:

### Term name
**Full Name (if acronym).**  
Definition paragraph.

**Project meaning.**  
How the term is used in this repo today.

**Current status.**  
Implemented, first-pass, deferred, or mixed.

**Where implemented in repo.**  
List code and/or design-doc locations if applicable.

---

## Glossary entries

> The entries below should be maintained as part of the project’s technical reference material.  
> When changing terminology in code or docs, update this page as part of the same work.