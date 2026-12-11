# AudioManager

Lightweight audio management for Linux desktops using PipeWire, WirePlumber and GTK 3.

## Design principles

- Discover outputs dynamically; never hardcode device names or counts.
- Use event-driven monitoring and minimal dependencies.
- Never restart PipeWire or WirePlumber to change routing modes.
- Keep virtual sink identifiers internal.
- Use per-device checkboxes and independent volume controls.

## Validation status

On Raspberry Pi 5, Debian 13, XFCE/X11, PipeWire 1.4.2 and WirePlumber 0.5.8, physical output discovery, aliases, volume controls, window-follow routing and dynamic simultaneous playback were tested. The simultaneous backend uses pactl load-module module-combine-sink and unload-module through pipewire-pulse. Restart-based combining was rejected because an HDMI output disappeared after service restart; reboot recovered both outputs.

## Dependencies

Python 3, GTK 3 introspection, PipeWire, WirePlumber, pipewire-pulse, gir1.2-wnck-3.0 and pulseaudio-utils. The latter added 664 kB on the test system.

## Roadmap

V0.7: panel integration, direct output checkboxes, automatic routing toggle, preference persistence and hotplug validation. The exact installed source has not yet been imported. This repository is not yet an installable release.
