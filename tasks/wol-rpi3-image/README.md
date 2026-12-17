# wol-rpi3-image

## Status
in progress (2026-12-15): task structure created, design not started. Deadline 2026-12-19.

## Context
- Type: new feature (personal project)
- Jira: none (personal task)
- Deadline: 2026-12-19
- Priority: unknown

Goal: build a Raspberry Pi 3 Model B image that can be flashed to an SD card and
boots the board. From the Pi it must be possible to:
- send a Wake-on-LAN magic packet to the personal PC on the home LAN;
- reach the Pi remotely over Tailscale (so the PC can be woken from anywhere).

Constraints:
- Validate the image in QEMU before flashing it to the board.
- Size is not a concern (big SD card); no need for a minimal image.
- Public GitHub repo (vitorml34/wake-on-lan-pc): no private data in git (PC MAC,
  Wi-Fi credentials, Tailscale key). Keep them in git-ignored files (`secrets/`, `*.env`)
  or a separate private repo, and inject them at build/flash time.
- Network: PC is on Ethernet. Pi will likely be on Wi-Fi (Ethernet if a cable turns up),
  so the image must support both.

## Next steps
- [ ] Answer open questions (see Notes)
- [ ] Choose build approach (see Notes: options)
- [ ] Write the image build script
- [ ] Boot the image in QEMU (`-M raspi3b`): check boot, SSH, `wakeonlan` present, tailscaled running
- [ ] Flash to SD card and boot on the real Pi 3B
- [ ] Join tailnet, send WoL to the PC from outside the LAN, confirm the PC wakes
- [ ] Check the PC side: WoL enabled in BIOS/UEFI and in the NIC (OS driver setting)
- [ ] Serial console (option B, see Notes): buy a 3.3 V FT232RL/CP2102 USB-TTL adapter, wire it
      to the Pi UART, enable `serial-getty@ttyUSB0` on the PC, `disable-bt` + `enable_uart=1` on the Pi

## Done
- 2026-12-15: created repo layout (`tasks/`, `docs/`) and this README.
- 2026-12-15: answers: deadline 2026-12-19, Pi on Wi-Fi (maybe Ethernet), PC on Ethernet,
  public repo, Tailscale login TBD.
- 2026-12-15: added workspace `CLAUDE.md`; commits use the personal Gmail (history rewritten).
- 2026-12-15: host tools installed: QEMU 8.2.2 (`raspi3b` machine available), qemu-user-static
  with binfmt (F flag, so chroot needs no copied static binary). Latest base image:
  `2026-12-15-raspios-trixie-arm64-lite.img.xz`.

## Notes
### Open questions
- PC MAC address and LAN broadcast address (needed for the WoL command; secret file).
- Tailscale login: TBD. Auth key at first boot, or manual `tailscale up` over SSH on the
  LAN? An auth key is a secret: never commit it.
- Wi-Fi: the Pi 3B radio is 2.4 GHz only, so the router must offer a 2.4 GHz SSID.
  The Wi-Fi to Ethernet path must forward broadcast (usually fine on a home router
  that bridges both); if not, send the WoL to the PC's unicast IP with a static ARP
  entry, or use a directed broadcast.
- QEMU cannot emulate the Pi Wi-Fi chip: Wi-Fi config can only be checked on the board.

### Serial console from the Pi to the PC (decided 2026-12-17: option B)
PC: ASUS PRIME B550M-K, Ryzen 5 3600 (no iGPU), Omarchy. The board has no serial port on the
back panel (the D-Sub/DVI-like ports are video outputs, which don't work without an iGPU); it has an
internal COM header.
- A: COM header + bracket cable + USB-RS232 adapter on the Pi. Gets kernel console and maybe
  the LUKS prompt, but needs opening the PC and extra cabling. Rejected for that reason.
- **B (chosen)**: 3.3 V USB-TTL adapter (FT232RL/CP2102) in a PC back-panel USB port, wired to
  the Pi GPIO UART: adapter TX -> pin 10, RX -> pin 8, GND -> pin 6. All cabling stays outside.
  - Leave adapter VCC unconnected (it is an output; tying it to the Pi rail back-powers
    the PC USB rail when the PC is off).
  - Set the adapter logic jumper to 3.3 V (often ships at 5 V).
  - Optional 1 kOhm in series on Pi TX, against leakage into the unpowered adapter.
  - Limits: login shell only after Linux is up; no BIOS, boot menu, kernel console or LUKS
    prompt. Remote LUKS unlock, if needed, is better done over the network (SSH in initramfs).

### Host vs Docker
Host tools for now (QEMU installed on the host). If more dependencies show up (e.g. a Yocto
build), move the build into a Docker container instead of installing more on the host.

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
