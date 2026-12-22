# CAN View

Shows the traffic of a CAN or CAN FD bus recorded in a file: the frames in the order of time,
the same frames by identifier with their periods, a filter and a search. One of the View
family of programs (Start View starts them).

![The CAN View window](img/okno.png)

- **Logs**: candump (`-l`, `-L`, and what it prints on the terminal), Vector ASC, PEAK TRC
  1.0–2.1, CSV with a header (SavvyCAN, python-can); the format is told from the contents.
  Export of what the filter leaves: candump, ASC, TRC, CSV.
- **Trace**: one frame a row, with its time (as in the log, since the start, or since the row
  above), channel, identifier, kind (FD, BRS, ESI, RTR, error), DLC, the time since the frame
  before it with the same identifier, the data in hex, decimal or characters. Only the rows in
  sight are in the page, so a log of millions of frames scrolls like a short one.
- **By ID**: every identifier once: count, share, period (mean, shortest, longest), last data
  with the bytes that changed; an identifier that fell silent is greyed.
- **Descriptions of the bus**: a DBC (value tables, floats, extended multiplexing), a printer
  firmware's `can_messages.toml` (TLV packets, fragments put together) or a board's `regs.json`
  (Modbus over CAN FD: frames put together, replies paired with their requests, registers by
  name) names the message of every frame and gives its signals in the Frame panel.
- **Plot**: the signals ticked in the Signals panel over the time of the log, one chart for
  each unit on a shared time axis; wheel or two fingers zoom; a cursor shared with the trace.
  Zoomed out, every pixel has the least and the greatest value, so a spike is not lost.
- **Filter and search**: `100-1FF !101 ch:can0 fd d0:12 m:engine s:Rpm>2000`; the same words
  find the next hit.
- **A mark** on the plot measures time and every signal's change to the cursor; the signals of
  the plot as a CSV table; a **project** file beside the log (`<log>.canview`) keeps the
  descriptions, the filter and the plot for the next time.
- **Frame panel**: the frame chosen field by field and byte by byte.
- English and Polish; a mouse or a finger.

- **A running bus**: connected to a sniffer (a node's firmware, `can-view-agent` beside a CAN
  adapter; `docs/protocols/sniffer.md`), frames come into the trace and the plot as they are
  sent; each bus's state, rate and load; the controller's state and error counters over time;
  the session kept on the disk as it comes. `can-view-agent` listens on this computer only
  unless started with `--host 0.0.0.0`.
- **Sending frames**: once or periodically, by bytes or by a DBC message's signals, only after
  Bus › Allow sending and only for a window that gave the node's token (Connect…, Token).

Not yet: BLF. The plan: docs/plan.md (in Polish).

## Installing

The packages are in the releases of
[CAN-View-release](https://github.com/ArkadiuszRaj/CAN-View-release/releases), each with a
bundled Node.js; Start View installs and updates CAN View from there by itself, and the program
offers its own updates (Help: the box at the bottom right).

- Linux: `can-view_<version>_amd64.deb` (`sudo apt install ./can-view_…deb`: /opt/can-view,
  the command `can-view`, the menu entry) or `can-view-<version>-x86_64.AppImage` (no
  installation). Both carry `can-view-agent` for this computer's SocketCAN interfaces;
  `can-view-agent_<version>_amd64.deb` is the agent alone, for a computer beside an adapter.
- Windows 10/11: `can-view-<version>-win64-setup.exe` (per user, no administrator) or the
  `-win64.zip`, unpacked anywhere.
- macOS: `can-view-<version>-macos-arm64.zip`, CAN View.app: drag it into Applications (not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway); for the Terminal `can-view-<version>-macos-arm64.tar.gz`, then `./install.sh` (or `--user`) in it.

The manual as PDF:
[CAN-View-manual.pdf](https://github.com/ArkadiuszRaj/CAN-View-release/releases/latest/download/CAN-View-manual.pdf),
[CAN-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/CAN-View-release/releases/latest/download/CAN-View-podrecznik.pdf).

Windows and macOS read logs and watch a running bus through a sniffer on the network (a node's
firmware, or `can-view-agent` on a Linux computer); this computer's own CAN adapters are read
on Linux only (SocketCAN).

## Running it

```sh
make                              # npm ci and the build
node bin/can-view.js drive.log    # opens the browser
node bin/can-view.js --demo       # a minute of a bus that does not exist
```

Node.js 22.13 or newer. The manual, also in the program (**Help**, F1):
docs/manual.md, in Polish docs/podrecznik.md. How it

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, smol-toml, React; in can-view-agent the C and
C++ libraries it is linked with): its THIRD-PARTY-NOTICES.
