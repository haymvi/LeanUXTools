# AudioManager — development checkpoint

## Product requirement
Extend the existing XFCE audio experience; never replace it with a reduced feature set. The intended final experience is one panel entry point, retaining the existing mixer, per-application volume, input/microphone controls, master volume and mute, multimedia keys, device profiles and existing settings. Add independent output volumes, multiple simultaneous outputs, editable output names, automatic window-to-display audio routing and persistent preferences. Reuse the existing mixer rather than unnecessarily recreating it.

## Integration decision
Keep the original XFCE PulseAudio panel plugin installed and enabled until functional equivalence and integration are validated. The V0.7 prototype uses Gtk.StatusIcon with a speaker icon, which is confusing because the original panel control remains present. The user reported that clicking the volume icon opens the original control. Tray visibility and actual prototype operation remain unverified. Investigate integration with the existing plugin or a compatible extension before choosing a final architecture. A single entry point is a target, not a completed feature.

## Current implementation
The existing Python/GTK3 core uses PipeWire, WirePlumber, pactl, Wnck/X11 and event-driven monitoring. Dynamic simultaneous playback through module-combine-sink was validated on the development machine. Avoid restarting PipeWire or WirePlumber: previous restarts caused an HDMI output to disappear. Preserve automatic routing and its systemd user service. The V0.7 prototype adds checkboxes, individual volume sliders, local aliases and a tray icon; a patch was supplied but successful execution and audio behavior have not been confirmed. The original interface was backed up and passed Python syntax compilation. The prototype is not a release.

## Remaining work, in order
1. Determine how to extend the XFCE control without losing any original feature; verify the tray behavior and provide a distinguishable temporary entry point if needed.
2. Validate manual single/multiple/zero-output selection, independent volumes and automatic/manual transitions. Review error rollback, mute ownership and restoration, existing stream routing and external mixer changes.
3. Implement persistent selection, safe startup, event-driven hotplug recovery and single-instance behavior. Review existing automatic routing limitations without expanding the product scope.
4. Prepare user-level installer/uninstaller, preserve unrelated settings, test installation and reboot, and verify all acceptance checks in validation.md.
5. Publish sanitized actual source, dependencies, installation instructions and release notes. Tag a stable release only after validation.

## Project organization
Keep development files, diagnostics, backups and logs inside the project directory under the user's Projects tree. Do not scatter files in the home directory or Downloads. Only OS integration files belong in their required XDG/systemd locations. Do not rename the existing local project directory until absolute service and launcher paths are migrated safely. Keep private machine-specific paths and data out of the public repository. English is the repository documentation and interface target language.

## Status
Public repository and documentation exist. Complete source publication, final integration, installer/uninstaller and V0.7 release remain pending. Do not describe the prototype as a finished release.
