# Patch Dependencies & Interactions

Reference quadrant — describes dependencies, ordering rationale, and interactions between DKVM QEMU patches.

## Dependency Graph

```mermaid
flowchart TD
    P1["0001: CPUID 0x80000026<br/>Foundational die-topology leaf"]
    P2["0002: x-force-cpuid property<br/>Force leaf + Zen4+ auto-detect"]
    P4["0004: bus-lock-detect flag<br/>DR6_BLD + KVM handling"]
    P6["0006: per-die L3 foundation<br/>Properties, storage, realize"]
    P7["0007: per-die L3 CPUID encode<br/>All 3 L3 encode sites"]
    P8["0008: per-die L3 passthrough<br/>Host passthrough mode"]
    P9["0009: hide KVM hypervisor<br/>Anti-detection hardening"]

    P1 --> P2
    P1 --> P6
    P6 --> P7
    P7 --> P8
```

Independent branches:
- **Bus-lock-detect** (0004) — standalone KVM feature, independent of the topology/cache patches
- **Per-die L3 cache** (0006 → 0007 → 0008) — primary feature of this patchset
- **Hide KVM hypervisor** (0009) — standalone anti-detection hardening, diverges from no patch

## Why This Order?

Patches are sorted for **correct build semantics** and **minimum conflict risk**:

| Priority | Reason |
|----------|--------|
| 0001 first | All die-topology patches depend on CPUID[0x80000026]. Without this leaf, `die_id` extraction and topology queries fail at runtime. |
| 0002 next | Needs 0001's CPUID handler to expose the leaf. Adds the property + auto-detect. |
| 0004 (parallel) | Independent of 0001-0002. Placed early to establish the KVM debug flag before the cache patches. |
| 0006 | Uses die topology from 0001 (`topo_info.dies_per_pkg`). Requires 0001's topology infrastructure. |
| 0007 | References `l3_cache_per_die[]` storage defined in 0006. |
| 0008 | Builds on 0007's CPUID encode infrastructure. Adds passthrough paths at same encode sites. |
| 0009 (parallel) | Independent of all others. Appended last; touches only `x86_cpu_expand_features()`. |

## Can Patches Be Applied Individually?

| Patch | Independently Useful? | Notes |
|-------|----------------------|-------|
| 0001 | **Yes** | CPUID[0x80000026] is a standard AMD leaf. Exposes die/module topology to guests independently. |
| 0002 | **Yes** | Property works with any model, not just EPYC-Turin. Auto-detect works for all Zen4+ CPUs. |
| 0004 | **Yes** | Bus-lock debug exception is a standalone KVM feature, independent of all other patches. |
| 0006 | **No** | Adds properties and storage but no CPUID changes — no guest-visible effect. Requires 0001 for die topology validation. |
| 0007 | **No** | CPUID encode changes need `l3_cache_per_die[]` from 0006. Without 0006, references to `env->l3_cache_per_die` won't compile. |
| 0008 | **No** | Passthrough support depends on per-die infrastructure from 0007 and encode sites it modified. |
| 0009 | **Yes** | Anti-detection hardening for `-cpu host,-kvm`. Touches only `x86_cpu_expand_features()`; no dependency on the topology/cache patches. |

## Interactions

### File Overlap

| Patch | Files Touched | Overlaps With |
|-------|--------------|---------------|
| 0001 | `cpu.c`, `kvm/kvm.c` | 0002, 0006, 0007, 0008 (cpu.c); 0004 (kvm.c) |
| 0002 | `cpu.c`, `cpu.h` | 0001, 0006, 0007, 0008 (cpu.c); 0004, 0006 (cpu.h) |
| 0004 | `cpu.h`, `kvm/kvm.c` | 0002, 0006 (cpu.h); 0001 (kvm.c) |
| 0006 | `cpu.h`, `cpu.c` | 0002, 0004 (cpu.h); all cpu.c patches |
| 0007 | `cpu.c` | all cpu.c patches |
| 0008 | `cpu.c` | all cpu.c patches |
| 0009 | `cpu.c` | all cpu.c patches |

### Specific Interaction Risks

**Bus-lock-detect vs. per-die L3** — independent features, same files:
- Both touch `kvm/kvm.c` (0001 + 0004) but modify different functions — no logical conflict.
- 0004 adds `DR6_BLD` define in `cpu.h`; 0006 adds per-die fields in same header — no overlap of lines.
- No functional interaction: bus-lock detection and cache topology are orthogonal.

**0004 vs. 0006 in cpu.h** — 0004 adds a single `#define DR6_BLD` near existing debug register defines. 0006 adds struct fields in `CPUX86State` and `X86CPU`. Different sections, no overlap.

## What Breaks If Order Changes

| Swapped Order | Effect |
|---------------|--------|
| 0002 before 0001 | Patch applies cleanly (adds property + auto-detect), but at runtime CPUID[0x80000026] has no handler → guest sees zeroes. Feature silently broken. |
| 0006 before 0001 | **Runtime bug.** `env->topo_info.dies_per_pkg` is 0 or bogus without 0001's topology setup. Per-die validation (die ≥ dies_per_pkg) incorrectly warns on all valid configs. |
| 0007 before 0006 | **Compile error.** `env->l3_cache_per_die` is undeclared. |
| 0008 before 0007 | **Compile error.** References `l3_cache_per_die` and encode functions added by 0007. Context lines in cpu.c CPUID switch won't match. |

### Summary of hard ordering constraints (patches that must precede):

```
0001 → 0002, 0006
0006 → 0007 → 0008
```

## Patch Table

| # | File(s) | Predecessors | Independently Useful? | Interactions |
|---|---------|-------------|----------------------|--------------|
| 0001 | `cpu.c`, `kvm/kvm.c` | none (foundational) | Yes | All later topology/cache patches depend on this. Introduces `encode_topo_cpuid80000026()` and KVM passthrough loop. |
| 0002 | `cpu.c`, `cpu.h` | 0001 | Yes | Adds property + auto-detect in `x86_cpu_expand_features()`. Adds `x86_is_amd_zen4_or_above()` inline. |
| 0004 | `cpu.h`, `kvm/kvm.c` | none | Yes | Defines `DR6_BLD`, modifies `kvm_handle_debug()`. No relation to cache/topology patches. |
| 0006 | `cpu.h`, `cpu.c` | 0001 | No | Adds `l3_cache_per_die[]`, properties, realize init, finalize. Largest patch. Adds `instance_finalize` to `X86CPU`. |
| 0007 | `cpu.c` | 0006 | No | Modifies 3 CPUID encode sites. No new types or properties. |
| 0008 | `cpu.c` | 0007 | No | Adds passthrough branches at the same 3 encode sites. Depends on 0007's per-die selection pattern. |
| 0009 | `cpu.c` | none | Yes | Clears hypervisor CPUID bits and `hyperv_features` when `expose_kvm=false`. Independent of all other patches. |
