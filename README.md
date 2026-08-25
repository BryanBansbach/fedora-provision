# Fedora Plasma Provisioning Playbook

Idempotent Ansible playbook for provisioning a fresh Fedora Plasma
install. Built around the RTX 3060 gaming/daily-driver box, but the
`enable_*` toggles in `group_vars/all.yml` are there so the same
playbook can target a future machine (System76 laptop, a VM) by just
turning off the roles that don't apply.

## Layout

```
site.yml              # main playbook - roles + tags + when-conditions
group_vars/all.yml     # toggles + all package lists (edit this first)
roles/
  base/                # dnf update, RPM Fusion, codecs, core CLI tools
  nvidia/               # proprietary NVIDIA driver (needs a reboot)
  system_config/       # btrfs snapper snapshots, grub-btrfs, fwupd
  devtools/             # modern CLI stack, VS Code, Azure CLI, PowerShell, k9s, Starship
  gaming/               # Steam, GameMode, MangoHud, ProtonUp-Qt
  content_creation/    # OBS, Kdenlive, Flameshot, GIMP, Inkscape, EasyEffects
  productivity/         # KeePassXC, Remmina, Thunderbird, Discord, OneDrive client
```

## Prerequisites (on the fresh Fedora install)

```bash
sudo dnf install -y ansible git
ansible-galaxy collection install community.general
git clone <your-repo-url> ~/fedora-provision
cd ~/fedora-provision
```

`community.general` is required for the Flatpak tasks (gaming,
content, productivity roles).

## First run: base + NVIDIA only

The NVIDIA driver needs a reboot before anything else installs
cleanly (akmod build, potential Secure Boot MOK enrollment), so run
it on its own first:

```bash
ansible-playbook site.yml --tags "base,nvidia" --ask-become-pass
```

Reboot. If Secure Boot is on, you'll hit a blue MOK enrollment
screen — choose **Enroll MOK**, set a temporary password, confirm it
on the next boot. After rebooting, verify with `nvidia-smi`.

## Second run: everything else

```bash
ansible-playbook site.yml --tags "system,devtools,gaming,content,productivity" --ask-become-pass
```

Or just re-run the whole playbook, base and NVIDIA tasks included —
every task here is idempotent, so re-running only touches what's
actually changed:

```bash
ansible-playbook site.yml --ask-become-pass
```

## Adding or removing software

Edit the package list variables in `group_vars/all.yml` and re-run
the relevant tagged role. Removing an entry does **not** uninstall
it automatically — Ansible only enforces `state: present` for what's
listed, so nothing gets ripped out from under you. If you want true
drift-correction (auto-remove anything not on the list), that's a
deliberate future addition, not the current behavior.

To skip an entire category (e.g. no gaming role on a future work
laptop), flip its `enable_*` value to `false` in
`group_vars/all.yml`.

## What's intentionally NOT in here yet

- **Dotfiles** (shell config, git config, per-app configs) — pair
  this playbook with `chezmoi` for a git-backed, per-machine-aware
  dotfiles layer once the base setup settles. Ansible = system/package
  state, chezmoi = user-space config is the common split.
- **Snapshot retention tuning** — `system_config` creates a snapper
  config with defaults; tune `TIMELINE_LIMIT_*` via
  `snapper -c root edit-config` once you know how much churn you're
  comfortable with.
- **Drift correction** — capturing what's installed outside this
  playbook. Run `dnf repoquery --userinstalled` periodically and fold
  anything worth keeping into the matching role's package list.

## Notes

- Targets Fedora Workstation (dnf/rpm-based) — not written for
  Silverblue/Kinoite.
- Localhost-only inventory — this manages the machine it runs on,
  not remote hosts.
- If a `dnf` task fails on a package name, check with
  `dnf search <name>` first — package names occasionally drift
  between Fedora releases.
