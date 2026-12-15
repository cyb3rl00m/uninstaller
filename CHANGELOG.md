# Changelog

## 1.1.2 - 2026-12-14
- Flatpak sizes were blank: flatpak prints the size with a no-break space, which turns into "?"
  in the plain C locale the app reads output in, so the size wasn't recognised (#3).
- A snapd service that doesn't respond no longer makes the list take up to 2 minutes to load:
  Snaps are skipped after 15 seconds instead (#3).

## 1.1.1 - 2026-10-20
- Fedora: uninstalling failed with `Unknown argument "--" for command "remove"` on dnf5 (#2).
- Fedora: "Dependency" labels and "Hide dependencies" now work with dnf5 (it renamed `--disablerepo`).

## 1.1.0 - 2026-10-15
- **Fedora support.** RPM packages are listed next to Snaps and Flatpaks and removed with `dnf remove`,
  including unused dependencies and leftover `.rpmsave` config files.
- Dry-run preview of every package dnf will remove; Fedora's protected packages get the core-package warning.
- "Dependency" labels and the "Hide dependencies" filter work on Fedora too.
- Fedora Atomic (Silverblue, Kinoite…) is detected: only Flatpaks and Snaps are listed there.
- Installer installs the right dependencies on Fedora (`dnf`) and Ubuntu (`apt`).
- Flatpak data in `~/.var/app` is no longer offered twice (`--delete-data` already removes it).

## 1.0.0 - 2026-10-13
- First public release.
- One searchable list of APT, Snap and Flatpak software with Uninstall buttons.
- Complete removal: purge + unused dependencies, snap `--purge`, Flatpak data and unused runtimes.
- Finds leftover folders in the home directory and moves the chosen ones to the Trash.
- Dry-run preview for APT removals; extra confirmation for core system packages.
- Leftover-config packages can be purged.
