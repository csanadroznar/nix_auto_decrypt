# nix_auto_decrypt
A way to not need to write the LUKS passw. all the time.


# Auto decrypt (NixOS: LUKS + TPM + Secure Boot)

> [!WARNING]
> These are my personal notes, not an official guide. They may contain mistakes or be out of date.
> I got this working on one laptop (MSI, Insyde BIOS, lanzaboote v1.2.0). These written steps have not been tested on a fresh install, and other hardware may behave differently.
> Changing Secure Boot keys and boot files can leave a PC unable to boot. Have a backup, your LUKS password and a NixOS USB stick ready, and use this at your own risk.

# INTRO

Problem: Every time on start computer asks decrypt password

Context: Nix

Possible solutions:
1.) Change to folder level encryption
2.) Decrypt from 2nd storage device
3.) **TPM decryption**

Why not:
1:: I want the entire disk encrypted, and do not want to write the password it manually in
2:: I do not have internal storage, nor want to carry usb stick
3:: BIOS and TPM key change (revertable), vulnerable to **swapped disk attack***

Thus I chose No. 3
Most sophisticated and safe somewhat.

\* only without PCR 15. With it, the TPM refuses after any disk has been unlocked in this boot; **PCRs are TPM registers that record what happened during boot.**

---

To be able to call the keys from the TPM chip (safely) we need **secure boot on**, this defends from 'Live USB boot attack': unsigned USBs do not start, and Microsoft-signed ones (e.g. Ubuntu) may start, but PCR 7 is then different, so the TPM does not give the key

With Secure Boot on, the firmware only starts files signed with a key it trusts (in db). The default NixOS boot files are not signed, so they would be refused.

We need to sign the boot files (systemd-boot and the stubs), so the firmware can check that they are ours. The stubs hold the hashes of the kernel and initrd. 
( signature = a hash of the file, signed with the private key. Even if one char changes, it will not boot )

---

## Secure boot

To enable it, we need to sign the boot files.

We sign it using the help of **Lanzaboote**(Nix only, 'lzbt'). It builds a small EFI stub and **replaces systemd-stub**.
(UEFI executable. Sets up initrd, kernel command line and gives these to the (ram) kernel)
That stub contains the paths and hashes of the kernel and the initrd (ESP('EFI System Partition') paths still on /boot)

Problem:: Someone could change the hashes in the stub, but then its signature no longer fits, and they can't make a new one without the private key (on the encrypted disk). The public key is saved in the firmware's memory (NVRAM), in a list named db. Changing that list needs a signature from a higher-ranked key (KEK or PK), or access to the BIOS menu, so set a BIOS password.

If the boot unexpectedly asks for the LUKS password, be suspicious (but tempering with the bootfile is improbable) : check the boot files before typing it in. (BIOS updates and key changes can also cause this)

### Pipeline:

At nixos-rebuild: the stub is hashed, and the hash is signed with the private key. The signature is stored in the stub file.

**Firmware** -> **systemd-boot** -> **LZBT stub** -> **kernel's built-in stub** -> **Kernel** -> **initrd** (systemd-cryptsetup gets the key from the TPM) -> **our system**

#### At boot:
1. The **firmware** rehashes the current stub and checks it against the signature, using the public key (NVRAM).
2. If it matches, the **stub runs**. It rehashes the kernel and initrd and compares them to the hashes stored inside it.
3. If those match, the **kernel starts**, and the **initrd gets the disk key from the TPM** and unlocks the disk. If the TPM refuses, it asks for the LUKS password.

If a signature or hash check fails, the boot is refused.

##### dbx: 
A list in NVRAM of things that are refused even with a good signature, such as bootloaders with known holes. Updated through BIOS updates or fwupd.

#### stubs

**/boot/EFI/Linux/**: the stubs, made and signed by lzbt
- nixos-generation-<x>-<hash>.efi: command line, plus paths and hashes of the kernel and initrd

**/boot/EFI/nixos/**: the files the stubs point to, copied there by lzbt
- kernel-<version>-<hash>.efi: the kernel, with its built-in stub (gets the memory map at boot)
- initrd-<version>-<hash>.efi: small temporary system with drivers and tools, unlocks the disk with the key from the TPM (or the LUKS password if the TPM refuses)

---

## Before starting

- A UEFI PC with TPM 2.0
- A disk already encrypted with LUKS2 (the TPM key can't be stored in LUKS1)
- The LUKS password. Never remove it, it is the way in when the TPM refuses
- The right names for the PC: `lsblk -f` shows the partition (mine `/dev/nvme0n1p2`) and the LUKS name (here `cryptroot`)
- Root must be mounted from /dev/mapper/cryptroot, not /dev/disk/by-uuid/.... Otherwise PCR 15 may not stop a swapped disk.

---

## Enroll the Secure Boot keys

1.) Install sbctl (Nix config, then rebuild), then **create the keys** (saved in /var/lib/sbctl):
```nix
environment.systemPackages = [ pkgs.sbctl ];
```
```
sudo sbctl create-keys
```

2.) **Enable lanzaboote in the Nix config**, then rebuild.

In flake.nix (`inputs` must be available: `outputs = { ... }@inputs:`):
```nix
inputs.lanzaboote = {
  url = "github:nix-community/lanzaboote/v1.2.0";
  inputs.nixpkgs.follows = "nixpkgs";
};

# in the host's modules list:
inputs.lanzaboote.nixosModules.lanzaboote
```

In the host's config (the file needs `{ lib, pkgs, ... }:` at the top):
```nix
boot.loader.systemd-boot.enable = lib.mkForce false;   # lanzaboote installs systemd-boot itself
boot.loader.systemd-boot.editor = false;               # no editing of the kernel command line in the boot menu
boot.lanzaboote = {
  enable = true;
  pkiBundle = "/var/lib/sbctl";
};
```

3.) Check that the boot files are signed:
```bash
sudo sbctl verify
```
(Kernels in /boot/EFI/nixos show as not signed. That is normal, do not delete them!)

4.) **Remove the factory keys** (PK, KEK, db) in the BIOS. Leave dbx alone.
This puts the firmware in Setup Mode. Keep Secure Boot off for now.
(The menu may be hidden: RCtrl + RShift + LAlt + F2)

5.) Save, boot into the OS, then enroll the new keys:
```bash
sudo sbctl status                    # Setup Mode must say Enabled
sudo sbctl enroll-keys --microsoft   # asks for your user password
                                     # --microsoft: also trust Microsoft's keys, some hardware firmware (option ROMs) needs them to start
```

6.) **Reboot, turn Secure Boot on in the BIOS**, then check:
```bash
sudo sbctl status                    # Secure Boot: Enabled
```

---

## TPM unlock

1.) In the Nix config, then rebuild:
```nix
boot.initrd.systemd.enable = true;
boot.initrd.systemd.tpm2.enable = true;
boot.initrd.systemd.emergencyAccess = false;
boot.initrd.luks.devices."cryptroot".crypttabExtraOpts = [
  "tpm2-device=auto"
  "tpm2-measure-pcr=yes"
];
```

2.) Turn on Secure boot
3.) Store a disk key in the TPM (asks for the disk password):
```
Z=$(printf '0%.0s' {1..64})
sudo systemd-cryptenroll --wipe-slot=tpm2 --tpm2-device=auto \
  --tpm2-pcrs=7+12:sha256=$Z+13:sha256=$Z+15:sha256=$Z /dev/<Enrypted partition>
```

- PCR 7: Secure Boot is on, with my keys
- PCR 12, 13: nothing extra was loaded from /boot
- PCR 15: the disk has not been unlocked yet in this boot

If one doesn't match, the TPM refuses and the boot asks for the LUKS password.

**When to redo:** if the boot asks for the password every time after a BIOS update, key change or dbx update run step 2 again.

## Undo

1.) Remove the key from the TPM (the boot asks for the LUKS password again), :
```
sudo systemd-cryptenroll --wipe-slot=tpm2 /dev/<Enrypted partition>
```
2.) To also go back to the factory keys: turn Secure Boot off in the BIOS, then restore the factory keys there. Keep Secure Boot off, the factory keys do not trust our boot files.

---

# Source

**Microsoft learn** - **TPM** - https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview

**Microsoft patents** - **NVRAM** - https://patents.google.com/patent/US10146942B2/en

**RedHat** - **LUKS** - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/security_hardening/encrypting-block-devices-using-luks_security-hardening

**Nix wiki** - **LUKS/LVM** - https://wiki.nixos.org/wiki/Full_Disk_Encryption

**Nix wiki** - **Secure boot** - https://wiki.nixos.org/wiki/Secure_Boot

**Github** - **Lanzaboote1** - https://github.com/nix-community/lanzaboote

**Nix wiki** - **Lanzaboote2** - https://wiki.nixos.org/wiki/Lanzaboote

**Github** - **Setup** (somewhat differes)- https://github.com/noamsto/nix-config/blob/main/docs/SECURE_BOOT_TPM_SETUP.md


---

### Recommendation:
Probably safer to follow claude. It knows more than me :(
OR follow the repo i named 'Setup' in Sources from @noamsto (but I am unsure if it covers agains swapped disk attack)

There are easier ways too, I in some (security) cases overdid. (my security goal was to defend from another usb if stolen, went maybe too far)

---

EOF
