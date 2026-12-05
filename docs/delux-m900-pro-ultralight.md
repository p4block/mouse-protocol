# DELUX M900 Pro Ultra-light 1K

Tested on Linux with OpenMouse Bridge. The cable enumerates as `1d57:fa24`.
The shared Xenta receiver enumerates as `1d57:fa60`. The receiver PID alone
cannot identify the paired mouse.

| Evidence | Observed value |
| --- | --- |
| Wireless battery input | `03 3d 40 01 25`, model `0x3d` at 37% |
| Wired identity reply | `0b 08 3d 70 83 01 01 00`; only the model byte is interpreted |
| Wired polling read | `06 09 01 01 fe 00 00 00 00`, 1,000 Hz |
| Sensor table | Report `0x04`, 52 bytes over USB and 56 bytes through the receiver |
| Lift-off distance | High nibble of sensor byte 3, 0 for 1 mm and 1 for 2 mm |

Capture offsets include the report ID. The sensor report uses a big-endian
sum of bytes 3 through 49 at bytes 50 and 51. The Windows configuration
driver's model-`0x3d` sensor encoder confirms the lift-off field. A wired
2 mm write was verified by reading the physical mouse back. The stock
DPI table was read over USB. The tests replay the captured sensor reports
and exercise DPI, polling, and lift-off writes against the fake device.

Configuration exchanges share the Xenta `0xa0` read handshake. A DPI edit
starts with a fresh sensor report and preserves untouched bytes and stage
bits. A model change detected during the receiver's write gap cancels
the queued write. Recovery from a stale wired handle invalidates the
identity until the reopened device replies as model `0x3d`. Stale-handle
recovery was also tested in Chromium against the running Bridge.

Firmware-version decoding and firmware updates are unverified for this revision.
