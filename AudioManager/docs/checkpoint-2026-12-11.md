# AudioManager — checkpoint, 2026-12-11

This checkpoint supersedes the implementation status in development-checkpoint.md. Development is paused at the user's request.

## Confirmed working integration
The user confirmed that the XFCE integration works. The existing xfce4-pulseaudio-plugin remains installed, including its original panel menu and multimedia keyboard shortcuts. Its mixer-command property now invokes src/scripts/open-mixer.sh, which resolves the project directory relative to itself and launches the Python GTK3 AudioManager. The redundant Gtk.StatusIcon was removed. Closing the window exits the GUI rather than keeping a second tray process alive. The original pavucontrol mixer remains accessible via a button currently labeled Full audio mixer. No audio service restart or plugin removal was required. Individual acceptance checks have not been separately confirmed.

## Local prototype changes
The V0.7 interface extends the existing V0.6.1 classes with independent output checkboxes and sliders, automatic-mode selection lockout, simultaneous playback via the existing combine_audio backend, zero-selection mute handling, and local alias editing without restarting WirePlumber. The combined virtual sink is excluded from the output list. The local patch was syntax-compiled successfully. The actual updated source has not yet been published. Existing automatic routing core and user service were retained. Backups and logs are stored within the local project; the original source snapshot was moved into its backups directory. Keep existing local directory paths until service and launcher migration is safe. Do not publish private paths or device data.

## User feedback and design decision
The current integration is functional but not the desired final user experience. The label Full audio mixer is misleading because pavucontrol does not include the new AudioManager functions. Opening a separate mixer is an interim workaround, not a unified solution. If retained temporarily, label it Open pavucontrol or equivalent. No label change has been installed yet.

The desired final design is one audio management interface accessible from the original panel entry point, preserving all existing mixer and panel capabilities and adding the new features. Proposed tabs: Outputs (multiple simultaneous outputs, individual volume, aliases, automatic window-follow), Inputs (microphone/source controls), Applications (per-stream volume and routing, including recording controls), Configuration (device profiles and preferences). Preserve pavucontrol's existing playback, recording, output, input and configuration functionality, including mute, channel controls and device selection. Preserve native panel keyboard shortcuts, media controls and scroll behavior. The proposed tab layout is a conceptual preview, not implemented code.

## Next technical investigation
Study upstream pavucontrol source, architecture, licensing, build dependencies and integration options. Compare extending pavucontrol against maintaining a separate GTK interface or extending the XFCE plugin. Prefer reuse of mature mixer functionality and low overhead. Do not commit to a fork before evaluating maintenance cost and compatibility. Do not remove the native plugin or working prototype during investigation. The user has not approved a final architecture.

## Outstanding correctness and release work
Persist manual selections and mute ownership across GUI invocations; current in-memory mute tracking can leave outputs muted after closing the GUI. Validate rollback on partial routing failure, external mixer changes, automatic/manual service transitions, safe startup and event-driven hotplug recovery. Verify single-instance behavior and existing automatic routing limitations. Test all acceptance criteria in validation.md, including reboot, and prepare a reversible user-level installer/uninstaller that restores the original mixer-command configuration. Publish sanitized actual source, dependency and installation documentation, and release notes before tagging a stable release. Do not claim that V0.7 is finished or published as software.

## Resume point
Start with the unified mixer architecture investigation and the outstanding correctness issues. The currently working XFCE integration should remain unchanged until development resumes. No further local commands are required for this checkpoint.
