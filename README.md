# Radxa Dragon Q8B PREEMPT_RT kernel build

This repository builds a PREEMPT_RT-enabled ARM64 Debian kernel package set for
Radxa Dragon Q8B (Qualcomm SC8280XP) using Radxa's matching `linux-qcom`
packaging tag `7.0.11-10`.

## Build

1. Push this project to your GitHub repository.
2. Open **Actions** and enable workflows if GitHub asks.
3. Run **Build Q8B PREEMPT_RT kernel** with **Run workflow**, or push a commit.
4. Wait for the job to finish. Download the `q8b-preempt-rt-debs` artifact.

The workflow uses a GitHub-hosted ARM64 runner. No compiler or build environment
is installed on the Q8B itself.

## Important technical notes

- Source packaging is pinned to Radxa `radxa-pkg/linux-qcom` tag `7.0.11-10`;
  its `src` submodule is pinned by that tag.
- The build modifies Radxa's `radxa.config` fragment to request
  `CONFIG_EXPERT=y` and `CONFIG_PREEMPT_RT=y`.
- The workflow checks generated kernel `.config` files and fails if it cannot
  verify `CONFIG_PREEMPT_RT=y`.
- This is a build pipeline, not a claim that the resulting kernel has booted
  successfully on your board.
- A successful kernel build does not prove 1 ms EtherCAT determinism. Boot,
  device-tree, storage, networking, IRQ affinity, cyclic latency, and EtherCAT
  behavior must all be tested on the actual Q8B.

## Installation safety

Keep the original Radxa kernel installed as a fallback. Do not remove the
stock `7.0.11-10-qcom` image or headers. Before installing any experimental
package, back up `/boot` and `/boot/extlinux/extlinux.conf`, verify the package
names and kernel release with `dpkg-deb -f`, and make sure you have a recovery
path (serial console or bootable recovery media).

Do not install every `.deb` blindly. In particular, inspect the generated
versioned image package and the Radxa meta-packages first. The running system
reports its source package as `linux-upstream`, while this build uses Radxa's
`linux-qcom` packaging; matching version strings alone do not prove they are
binary-package interchangeable.

## Target

- Board: Radxa Dragon Q8B
- SoC: Qualcomm SC8280XP
- Architecture: ARM64
- OS: Debian 13 (trixie)
- Intended workload: LinuxCNC + IgH EtherCAT + CiA402
- Desired servo cycle: 1 ms (requires real hardware validation)
