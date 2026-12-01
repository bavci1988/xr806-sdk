# XR806 WLAN firmware notes

Findings from reverse engineering `bin/xradio_v3/wlan_fw.bin` and
`lib/xradio_v3/libxrwireless.a` (the objects keep full DWARF debug info).
The sections on the stock firmware are not verified on hardware unless they say so. The sections on the
esphome-xr806 modules describe code that runs on a Tuya WXU module (TRV16 thermostat).

## Wake sources

- ARP requests do not wake the CPU (found earlier by reverse engineering).
- Home Assistant's API keepalive does: aioesphomeapi sends a `PingRequest`
  when it has received no valid message from the device for 20 s
  (`KEEP_ALIVE_FREQUENCY`). Any message from the device resets that timer, and
  an unsolicited `PingResponse` has no handler, so Home Assistant drops it.

## `wlan_fw.bin` layout

The file is a patch for the ROM of the WLAN core, not a full firmware.

- Header: magic `XR01`, then records of `{flags, load address, length}` and
  the data. A record with `flags = 1` and length 0 ends a group.
- First group (ARM code and data at `0xfff00000`): reset code that sets up
  the stacks of the ARM modes, then jumps into ROM (`0x000054e7`, Thumb), and
  at `0xfff00200` a table of function pointers into ROM (`0x0000xxxx`,
  `0x0001xxxx`) and into the patch (`0xfff0xxxx`, `0x0900xxxx`). The patch
  replaces single entries of that table.
- Second group (Thumb code at `0x09000400` and `0x09009c00`, about 13 KB),
  followed by register tables at `0x0ab8xxxx` and more code at `0xfff01098`.

Most of the MAC layer lives in the ROM of the WLAN core. The ROM is not in the
M33's address space (only the 96 KB WLAN SRAM is, at 0x68000000). It was read
through the stock firmware with the register debug request (MIB 9) and is kept in
the private Porting-lab repository (`WXU_XR806_wlan_core_rom_128KiB.bin`,
CRC-32 `6F0973D7`).

Full record format: `{0, address, length, data}` loads, `{1, entry, 0}` ends a
group and is followed by a 4-byte group header, `{2, length, data}` is a
register write list. Load addresses: 0xFFF00000/0xFFF00200/0xFFF01098/
0xFFF088B0/0xFFF0A1F8/0xFFF0A22C, 0x09000400/0x09001884/0x09009C00/0x0900BB84,
register tables at 0x0AB81000 and 0x0AB88400..0x0AB88C00. The host driver maps
WLAN 0xFFF0xxxx to 0x6800xxxx and WLAN 0x0900xxxx to 0x6800C000 + offset
(`FW_ADDR_TO_APP_ADDR`); 0xFFF0C000 and 0x09000000 are the same RAM.

## TCP keepalive offload ("P2P server")

`wlan_ext_request()` turns the four commands into MIB writes
(`xradio_user_config()` in `libxrwireless.a`):

| Command                           | MIB    | Length |
|-----------------------------------|--------|--------|
| `WLAN_EXT_CMD_SET_P2P_SVR`        | 0x1076 | 92     |
| `WLAN_EXT_CMD_SET_P2P_WKP_CFG`    | 0x1077 | 432    |
| `WLAN_EXT_CMD_SET_P2P_KPALIVE_CFG`| 0x1078 | 400    |
| `WLAN_EXT_CMD_SET_P2P_HOST_SLEEP` | 0x1079 | 4      |

- For `P2P_SVR` the driver overwrites `EncHdrSize`/`EncTailSize` with the
  802.11 cipher overhead (WEP 4/4, TKIP 8/12, CCMP 8/8). The firmware builds
  and encrypts the 802.11 frames itself.
- The vendor example (`project/common/cmd/cmd_wlancmd.c`) sets
  `TcpSeqInit = lwip_getsockack()` and `TcpAckInit = lwip_getsockseq()`, which
  return the PCB's `snd_nxt` and `rcv_nxt`.
- The firmware reports back only a server index and a state
  (`xr_msg_ipc_p2p_ind_proc`, inlined in `xr_msg_rx_process`): 2 = wake packet,
  3 = keepalive lost. It reports no sequence number and no count of sent
  packets.
- The keepalive sends one fixed payload. Encrypted API frames need a new Noise
  nonce for every frame, so a repeated frame cannot carry more than one valid
  message.

In esphome-xr806 the option `xr806: ha_wifi_fw_keepalive:` uses these four commands, but with its own keepalive
code in the WLAN firmware (next sections). The vendor keepalive is not used.

## Vendor keepalive in firmware 02.132 (replaced by esphome-xr806)

This describes the stock file. esphome-xr806 puts its own modules over this code; see the next section.

The ROM's MIB write dispatcher (0x14674) first calls a patch hook through a
function pointer (0x0900A226). MIBs 0x1076..0x1079 are handled entirely there:

| Address | Role |
|---|---|
| 0x0900A226 | MIB pre-handler: 0x1076 copies the server table (to 0x0900BB8C, 0x1C per server: +8 Enable, +0xA IPIdInit, +0xC TcpSeqInit, +0x10 TcpAckInit), 0x1077 the wake table, 0x1078 the keepalive table, 0x1079 sets host sleep |
| 0x0900A330 | MIB 0x1078: per enabled server a retransmit timer, then **an immediate send** (`bl 0x0900A6C8` at 0x0900A374), then the period timer (`KeepAlivePeriod_s` x 10^6 us) |
| 0x0900A6C8(i) | send: TCP frame via 0x09009DAC(vif, i, 1), retry count +1, retransmit timer `TxTimeOut_s` |
| 0x09009DAC | builds the IPv4/TCP frame; copies the payload at 0x09009E0C from keepalive entry i (+6 length, +8 payload) |
| 0x0900A720(i, ack) | ACK received: sequence += PayloadLen, IP ID += 1, retransmit timer stopped |
| 0x0900A75C | period timer: sends for every enabled server |
| 0x0900A7A6(i) | retransmit timeout: resend, or after `TxRetryLimit` disable the server and report state 3 (0x0900A5B8) |
| 0x0900A3C6 | UDP keepalive, only called for `TcpOrUdp & 2` |

Run-time state per server at 0x0900BBE8 + 0x1C + i*0x24 (WLAN address; M33
0x68017C04 + i*0x24): +0 sequence, +4 acknowledgement, +8 IP ID, +0xC retries,
+0xD frame in flight. The number of acknowledged keepalive frames is
`(sequence - TcpSeqInit) / PayloadLen`. The IP ID is no frame counter: it is
also increased by 0x09009FE6, which acknowledges data from the peer and is
called by the receive filter (0x0900A15A) and the wake pattern match
(0x0900A1C2). Verified on hardware: after 2 acknowledged frames the IP ID had
grown by 11.

## esphome-xr806 modules (`ha_wifi_fw_keepalive`)

Source: `esphome/components/xr806/build_support/wlan_fw_module.py` and `wlan_keepalive/keepalive.c`, `sleep.c`,
`rom.h` in esphome-xr806. Host side: `api_keepalive_offload.cpp`, `wlan_fw_swap.cpp`, `standby_controller.cpp`.

### Build

- The build takes the stock `wlan_fw.bin` of this SDK (02.132, SHA-256 `0d08b6c6…`), compiles the two modules for
  the WLAN core (ARM926EJ-S, Thumb) and writes the result to the build directory. Nothing changed is stored in a
  repository. Any other stock file is refused.
- The modules lie over the vendor keepalive, the vendor sleep handler and the debug hooks, inside data the stock
  file already loads, so the file keeps its size. Free code areas: 0x09009D84..0x0900A820 (with two words that
  other functions read left in place), 0x0900B6DC..0x0900B830 and 0x0900B408..0x0900B4F4, 3248 bytes in all.
- The modules are compiled with the toolchain of the build (GCC 10.3 under PlatformIO, 13.2 with the SDK's own
  build) and need about 3150 to 3160 bytes. Copying, clearing and comparing memory use the ROM's own functions
  (0xECE1, 0xED13, 0xED21) to keep them small; a test checks that at least 64 bytes stay free.
- Module data is in the vendor keepalive's data area (0x0900BB8C..0x0900BFB0), which the file does not load. The
  vendor keepalive's initialisation function (0x0900076C) becomes a jump to `module_init`, which clears it.
- The file's checksum is the last word of record type 4: all 32-bit words of the file sum to zero.

Changed words of the firmware:

| Address | Stock | Now |
|---|---|---|
| 0xFFF0072C | 0x0900A013 | `keepalive_receive` (receive hook) |
| 0xFFF00730 | 0x0900A227 | `keepalive_mib` (MIB pre-handler) |
| 0x09001388 | 0x0900B6DD | `sleep_event` (handler of event 4) |
| 0xFFF00438 | 0x00019223 | `sleep_idle` (idle hook) |
| 0xFFF00468 | 0xFFF09041 | `sleep_timer_start` |
| 0xFFF000D4 | 0x000054E7 | `sleep_warm_start` (warm start in the reset code) |
| 0xFFF00448 | 0x0900B53D | `sleep_set_timing` (wake timing) |
| 0xFFF0041C..0xFFF00434 | debug hooks in the patch | the ROM's empty functions, as in firmware 02.138 |

### Keepalive module

- Configured with the vendor's MIBs, so the driver needs no change. 0x1076 gives the TCP connection (server 0
  only). 0x1077 is accepted and ignored. 0x1078 gives period, timeout, retry limit, a stop count, the frame length
  and the number of frames. 0x1079 is host sleep.
- The host writes the frames directly through the WLAN RAM window before it sends MIB 0x1078: `struct keepalive` is
  at 0x0900BB8C (M33 0x68017B8C), the state (sequence, acknowledgement, IP ID, retries and flags) at +4, the frames
  at +0x3C. The list holds 704 bytes: 30 frames of an encrypted `PingResponse` (23 bytes).
- Every period the module sends frame k = `(sequence - TcpSeqInit) / frame length` as a TCP segment with PSH|ACK.
  The first frame goes out one period after configuration, not while the host suspends the WLAN.
- A frame counts only when the peer's acknowledgement number is its sequence plus its length. A frame that is not
  acknowledged is sent again after the timeout (5 s); after the retry limit (3) the keepalive stops and the host
  is woken with state 3.
- After the stop count or the last frame nothing more is sent. Home Assistant then pings after its own idle time
  (20 s), and that data wakes the host. This is the planned wake.
- While host sleep is set, the receive hook passes these to the host and drops other IPv4 packets:
  - segments of the keepalive connection that need the host: data, FIN, RST, a segment below the host's `rcv_nxt`,
    a segment without ACK;
  - a TCP SYN (no other flag, not a fragment) to port 80, 3232 or 6053: web server, OTA and a new API connection.
- Data from the peer that also acknowledges the frame in flight is dropped while the host sleeps; the peer sends
  it again and that copy goes to the host. Passing such a segment stalled the WLAN core with the vendor firmware.
- The first IPv4 frame passed to the sleeping host is also announced with the wake message (type 0x0811,
  state 2). A frame handed to the sleeping host keeps the core out of deep sleep, and its clock stands still in
  that state; without the message a frame that fails to wake the host would leave the core stuck until the host's
  own timer.

### Host side of the keepalive

- Before standby the API encrypts the frames as usual; the socket write is caught (`lwip_write` is linked through
  a wrapper), and the frames go to the firmware with lwIP's sequence numbers.
- Frames built per sleep: (time left until the planned wake - 40 s) / `ping_interval`, plus one spare, at most 30.
  The planned wake is `wake_after` after the last one; a wake by Home Assistant, a browser or OTA does not move it. The firmware stops
  one frame before the end of the list; the host sends the remaining frames after the wake.
- After the wake the host reads the state, moves lwIP's sequence by the frames the firmware sent and sends the
  frames it did not send, so the Noise counters of both sides match. They go out in one write: written one by one,
  each became a segment of its own and filled lwIP's queue of unacknowledged segments (17 on LibreTiny). Anything unexpected closes the API
  connection, and Home Assistant connects again.
- The flash image keeps the stock `wlan_fw.bin`. `XR806WlanFirmwareSwap` loads the changed firmware 60 s after the
  station connected, by restarting the WLAN core, and goes back to the stock firmware when the station does not
  connect again within 120 s. With `load_at_boot: true` the changed firmware is loaded at boot; after three starts
  in a row without a confirmed connection the stock firmware is used until the next firmware update.

### Sleep module

The vendor sleep handler (the same code in 02.132 and 02.138) rebuilt in C, with these additions:

- `sleep_record` at 0x0900BEA8 (24 words, magic `SLP1`): the last sleep entry and a count of warm starts that
  reached the reset code. The host reads it after the core stopped answering.
- Timers are never started with less than 4 us. The ROM writes a shorter delay straight into the hardware timer,
  while its own timer processing never programs less than 4 us.
- A lead time longer than the sleep no longer wraps around to the longest sleep, and the wake compare is at least
  a minimum number of ticks ahead of the counter. The real values never fail these checks.
- The idle hook tells the power controller to stay awake while a reason to stay awake exists ("the core
  overslept": the core's clock stood still in the idle wait while the host slept).
- The waits of the power controller when it switches the WLAN domain on (WLAN device data file, element 0xC3:
  125 us for the supply and 563 us for the oscillator) are raised to 500 us and 2000 us.

### ROM timers

ROM timer list: head at 0xFFF01C6C, nodes `{next, prev, expiry, callback, argument}`, start 0xEDE2 (stops first
when `prev` is set, inserts sorted with interrupts off, programs the hardware timer when the node becomes the
head), stop 0xEEB4, init 0x195B0 (does not unlink). Time is `[0x0AC00004] + [0xFFF0560C]`. Stopping the head timer
clears the pending-timer flag (0xEF4C with 0x10) but does not program the hardware timer for the next node.

## "Device cannot wakeup" hang

The WLAN core sometimes did not come back from a deep sleep while the host was in standby; the driver then
reports `Device cannot wakeup`. It also happened with the stock firmware and with firmware 02.138. The sleep
record showed that "go" was written to the power controller and the reset code never ran again.

With the current modules (longer power-up waits, idle hook, timer minimum) the device ran 792 standby cycles of
about 254 s in a row without a hang. Which of the changes ended the hangs is not known; they were not
tested one by one.

## Host standby refused by the driver

`xr_wlan_suspend` (`xr_pwrmgr.o` in `libxrwireless.a`) refuses the suspend, without naming a reason, when
`bh_error` (`xr_drv_common` + 0x1E4) is set or the stay-awake timer at `xr_drv_common` + 0x1C0 runs.

- `xr_pm_set_active_tmo` starts that timer: join (3 s), scan, authentication frame (5 s), restart of the upper
  layer, user configuration, and `xr_ap_ps_manager`. The last one runs when the firmware reports buffered
  broadcasts after a DTIM beacon, for DTIM period x (beacon interval + 20) ms, about 350 ms.
- On the device about 2.7 % of the standby attempts were refused, all with the timer running at entry.
- esphome-xr806 waits for the timer as the last step before the suspend (up to 400 ms in steps of 10 ms,
  `keepalive_offload_wait_for_driver`). With that, 252 cycles had 14 cases with the timer running, waits of 10 to
  50 ms, and no refusal.
- A WLAN scan (ESPHome scans up to three times after connecting unless `post_connect_roaming: false`) keeps the
  timer running for longer than these waits, so the next one or two suspends after a scan are refused.

## PRCM register 0x260

`PRCM->BLE_RCOSC_CALIB_CTRL0`, the calibration of the RC oscillator. Bits 24..26 are its state: `22010280` is
"wait for the timer", `23010280` is "wait for the calibration to finish". Both values appear in normal operation.
