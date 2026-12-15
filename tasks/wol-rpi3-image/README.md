# wol-rpi3-image

## Status
in progress (2026-12-15): task structure created, design not started.

## Context
- Type: new feature (personal project)
- Jira: none (personal task)
- Deadline: unknown
- Priority: unknown

Goal: build a Raspberry Pi 3 Model B image that can be flashed to an SD card and
boots the board. From the Pi it must be possible to:
- send a Wake-on-LAN magic packet to the personal PC on the home LAN;
- reach the Pi remotely over Tailscale (so the PC can be woken from anywhere).

Constraints:
- Validate the image in QEMU before flashing it to the board.
- Size is not a concern (big SD card); no need for a minimal image.
- Personal project: nothing goes to sandbox-vlima (Padtec notes repo). Remote copy
  goes to the personal GitHub account (vitorml34).

## Next steps
- [ ] Answer open questions (see Notes)
- [ ] Choose build approach (see Notes: options)
- [ ] Install host tools (qemu-system-aarch64 is not installed; docker is)
- [ ] Write the image build script
- [ ] Boot the image in QEMU (`-M raspi3b`): check boot, SSH, `wakeonlan` present, tailscaled running
- [ ] Flash to SD card and boot on the real Pi 3B
- [ ] Join tailnet, send WoL to the PC from outside the LAN, confirm the PC wakes
- [ ] Check the PC side: WoL enabled in BIOS/UEFI and in the NIC (OS driver setting)

## Done
- 2026-12-15: created repo layout (`tasks/`, `docs/`) and this README.

## Notes
### Open questions
- PC MAC address and LAN broadcast address (needed for the WoL command; keep out of git
  if the repo is public).
- Pi network: Ethernet or Wi-Fi? (Pi 3B Wi-Fi is 2.4 GHz only.) WoL packets are sent
  on the LAN, so either works as long as the Pi is on the same L2 segment as the PC.
- Tailscale login: auth key at first boot, or manual `tailscale up` over SSH on the LAN?
  An auth key is a secret: never commit it; inject it at build or flash time.
- GitHub repo: private or public?

### Build approach options (to decide)
1. Customize the official Raspberry Pi OS Lite (arm64, Bookworm) image: loop-mount,
   chroot with qemu-user-static, install `wakeonlan`/`etherwake` + tailscale, enable SSH,
   add user. Fast, simple, well-supported Pi firmware. **Initial preference.**
2. pi-gen (the official RPi OS build tool) with a custom stage. Reproducible from scratch,
   but slower and heavier.
3. Buildroot/Yocto: full control, but much more work; not needed since size is no concern.

### QEMU validation notes
- `qemu-system-aarch64 -M raspi3b` emulates the Pi 3B (needs kernel + DTB from the
  boot partition, image size padded to a power of two). Networking there is USB-only
  (`-device usb-net`), slow but usable for SSH and a tailscale check.
- Alternative for quicker functional tests: `-M virt` with a generic arm64 kernel,
  but it does not test the Pi boot path.
