# LFF Office Word

LFF Office Word is a Tk text editor. Its LPM package installs the application command `lffword` and requests the host's Tk bindings through its native package manager.

Build the release asset with `lpm build . 1.0.0`, then publish `dist/lffword-1.0.0.lpm` on the `v1.0.0` GitHub Release. Install it with `lpm install lffword 1.0.0`. Add `~/.local/bin` to `PATH` to run the command.
