# Files over Serial

**New in 3.2.0.** The firmware answers a small file protocol on its serial console, so a PC
holding the board's USB cable can list, read and write the board's files while it runs —
without Wi-Fi or BLE. Its main use is keeping `/home` across a full re-flash.

This is a developer tool: the PC side is `tools/fmrb_serial_fs.rb` in the
[fmruby-core](https://github.com/family-mruby/fmruby-core) repository.

## Which line

The board listens on its console line, the same one the boot log comes out of:

| Board | Line |
|---|---|
| NARYA v3 (Retro, ESP32-S3) | UART, through the board's USB-serial chip (the S3's own USB is the keyboard's) |
| P4-Nano | UART, through the board's USB-serial chip |
| Tab5, AtomS3R, StickS3 | The chip's own USB (USB-Serial-JTAG) |

Every ESP32 build has it, release builds included. The simulator, the Linux program and
Studio have no console line and no such service. Firmware before 3.2.0 does not answer
(the tool exits with status 3).

## What it can reach

**Every file, keys and passwords included** — the Wi-Fi password and the Asterism keys too,
in release builds as well. Whoever holds the cable is taken to be the machine's owner. The
Wi-Fi and BLE routes keep their own rules (see [Who can connect](remote_desktop.md#who-can-connect));
this does not open them.

The tool never prints a file's contents for `backup` and `restore`, only paths and sizes. A
backup holds your Wi-Fi password and service keys: keep it where only you can read it.

## Using it

Run it from a checkout of fmruby-core:

```
ruby tools/fmrb_serial_fs.rb info                       # board, name, firmware version
ruby tools/fmrb_serial_fs.rb ls    /home
ruby tools/fmrb_serial_fs.rb get   /home/notes.txt
ruby tools/fmrb_serial_fs.rb put   my.app.rb /app/usr/my.app.rb
ruby tools/fmrb_serial_fs.rb pull  /home/slides ./slides       # a whole tree
ruby tools/fmrb_serial_fs.rb push  ./slides /home/slides
ruby tools/fmrb_serial_fs.rb backup                     # /home, keys and all
ruby tools/fmrb_serial_fs.rb restore <backup dir>
```

The other commands are `del` (a file or an empty folder), `mkdir`, `md5`, `df` and `reboot`.

- **The port** is `-p PORT`, else `$FMRB_SERIAL_PORT`, else the one `rake check-port` cached,
  else `/dev/ttyUSB0`. Only one program can hold it: close a serial monitor first.
- **Opening the port restarts** NARYA v3 and the Tab5. The tool waits for the board to come
  up and answer (`--wait`, 60 seconds by default); `--settle S` also waits for the boot log to
  go quiet.
- **Speed.** On a UART the tool asks for 921600, then 460800, then 230400 baud, and stays at
  115200 when none gets through (`--baud 115200` stays there from the start). The USB boards
  have no speed to set. Every line carries a CRC-32 and is sent again when it does not match,
  so a poor line is slow, not wrong. A `/home` of about 350 KB takes about 6 seconds on
  NARYA v3 at 921600, and under 2 seconds on the Tab5.
- **A file sent with `put`** lands as `<path>.part` and replaces `<path>` only after the
  board has read it back and checked it.
- **Exit status**: 0 done, 1 the board refused or the transfer failed, 3 no board answered
  (an older firmware, the wrong port, or another program holding it).

The tool is one file that needs only Ruby's standard library and `stty`, so it can be copied
to whichever Linux PC the board is plugged into and run there.

### Backing up and restoring /home

`backup` copies the board's `/home` into a folder (by default a dated one under
`~/asterism_keys/devices/<machine>-<MAC>/`; give a folder to choose), with folders readable
only by you, and writes `manifest.json` last. Run it again on the same folder to finish an
interrupted one. The layout is the same as the [Wi-Fi backup](remote_desktop.md#files-and-apps-over-wi-fi),
so either tool restores either backup.

`restore` writes back the files that differ and lists what the board has in `/home` that the
backup does not, without deleting it. Then it restarts the board, so that what is running
does not write its old copy of the settings back over them (`--no-reboot` leaves it running).

## Keeping /home across a full flash

A full flash rewrites the storage partition, and `/home` with it. When you build the firmware
yourself, fmruby-core has a task that does the whole round:

```
rake flash:keep_home_serial
```

It backs `/home` up over the serial line, writes the whole image, waits for the board to
come up, writes `/home` back and restarts the board, so its Wi-Fi settings and keys are in
effect again. Options:

| Option | Effect |
|---|---|
| `BACKUP=dir` | Skip the backup and write that backup back |
| `BACKUP_DIR=dir` | Where the backup goes |
| `STORAGE_ONLY=1` | Write only the storage partition |
| `SERIAL_BAUD=115200` | Do not try the faster speeds |
| `PORT=` | The serial port |

A board still running firmware older than 3.2.0 cannot answer. Either write the new firmware
first with `rake flash:app` (which keeps the storage partition) and then run
`keep_home_serial`, or use `READ_FLASH=1 DEVICE=<machine>-<MAC>`, which reads the whole
storage partition with esptool instead — the older and much slower way.

## Related

- [Tools](index.md) — every development tool, and the machines each works on
- [Remote Desktop](remote_desktop.md#files-and-apps-over-wi-fi) — the same jobs over Wi-Fi
- [Firmware Update](../getting_started/firmware_update.md)
