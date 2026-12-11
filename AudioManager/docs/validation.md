# Release validation

## V0.7 acceptance checks

- [ ] Panel icon opens the audio controls.
- [ ] Physical outputs appear once, with independent volume controls.
- [ ] One selected output plays audio individually.
- [ ] Multiple selected outputs play simultaneously.
- [ ] No selected outputs means muted playback.
- [ ] Automatic window-follow mode remains functional.
- [ ] Manual and automatic modes do not conflict.
- [ ] Preferences survive logout and reboot.
- [ ] Output hotplug is handled without periodic polling.
- [ ] Routing changes do not restart PipeWire or WirePlumber.
- [ ] Renaming outputs does not restart audio services.
- [ ] Installation and removal work without disturbing unrelated audio configuration.
- [ ] Source and documentation contain no machine-specific private information.

## Baseline

Dynamic simultaneous playback was validated on Debian 13, XFCE/X11 and Raspberry Pi 5 using PipeWire 1.4.2 and WirePlumber 0.5.8. V0.7 checks above remain pending until tested against the complete implementation.
