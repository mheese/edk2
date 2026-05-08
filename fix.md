  That's a clean GICv3 boot. The dmesg output is what we wanted to see ¿ Linux finding all 8 redistributors at the right addresses (0x080a0000 + 0x20000 per CPU = 128 KB granularity,
  which matches GIC v3 redistributor frame size), and ACPI routing through GIC. The patch worked exactly as the analysis predicted.

  You should now see the original benefit you were hoping for ¿ the hrtimer: interrupt took 17845561 ns events should drop in frequency and the lag during interrupt-heavy moments (likely
  virtio-fs traffic) should be noticeably better. Worth keeping an eye on dmesg over a few hours of normal use to confirm.

  A few follow-ups worth doing, in rough order of value:

  1. Submit upstream. The patch is a real fix for a real environment. The cleanest landing place is edk2-devel@lists.tianocore.org with a commit message that names the cause precisely. If
   you want me to draft it, I can ¿ it would be roughly:

  ¿ ArmPkg/ArmGicDxe: trust platform-discovered GIC redistributor base

  ¿ InterruptDxeInitialize chooses between the GICv2 and GICv3 driver based on ID_AA64PFR0_EL1.GIC (via ArmHasGicSystemRegisters). On Apple Silicon under HVF, this field reads as 0
  because the host CPU does not implement FEAT_GICv3, even when QEMU is presenting a fully functional emulated GICv3 (with ICC_*_EL1 trapped to QEMU's emulation). The CPU ID register is
  therefore not authoritative under all hypervisors.

  ¿ Platform code (e.g. ArmVirtGicArchLib) sets PcdGicRedistributorsBase from FDT/ACPI to a non-zero value when, and only when, a GICv3 redistributor is described. This is a more reliable
   signal than the CPU ID register: it reflects what the platform actually exposes.

  ¿ Use it as a positive override: if the PCD is non-zero, take the GICv3 path. Otherwise fall back to the existing CPU-feature probe so behaviour is unchanged on real hardware and on
  hypervisors where the ID register is correct.
  2. File the QEMU diagnostic-warning patch I sketched earlier (hvf.c:961 read-back-and-warn). Independent of the EDK II fix, that warning would have made your debugging take five minutes
   instead of an evening, and it's a strict improvement for any future user who hits the same Apple HV limitation.
  3. Optional: the GICR_WAKER side-quest. Still architecturally correct to add and harmless under QEMU, but no longer urgent ¿ you have working GICv3 now.

  Want me to draft the upstream commit / cover letter for #1, or is that something you'd rather handle yourself?
