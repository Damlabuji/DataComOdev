# Error Detection over a Noisy Channel

A client–server simulation that shows how classic error-detection codes catch (or miss) transmission errors. A **sender** computes control information, a **server** acts as a noisy channel and deliberately corrupts the data, and a **receiver** recomputes the check and reports whether the corruption was detected.

Built in Python with raw TCP sockets, as a Data Communications course project.

```
Sender  ──►  Server (noisy channel)  ──►  Receiver
```

## Error-detection methods

| Method | Implementation |
|---|---|
| Even parity bit | Counts set bits across the payload |
| 2D parity | Row and column parity over an 8-bit character matrix |
| CRC-16 | CRC-16/CCITT (poly `0x1021`, init `0xFFFF`), bit-by-bit |
| Internet checksum | 16-bit one's-complement sum (IP style) |
| Hamming (7,4) | Per-nibble parity bits used as control information |

## Corruption types injected by the channel

Bit flip · character substitution · character deletion · character insertion · character swapping · burst error

## Packet format

```
DATA|METHOD|CONTROL_INFO
```

The receiver parses the packet, recomputes the control information with the same method and prints `DATA CORRECT` or `DATA CORRUPTED`.

## Running

Run each component in its own terminal, in this order:

```bash
python server.py     # channel – waits for receiver, then sender
python receiver.py
python sender.py     # type a message and pick a method
```

## Screenshots

| Sender | Server | Receiver |
|---|---|---|
| ![sender](screenshots/sender.png) | ![server](screenshots/server.png) | ![receiver](screenshots/receiver.png) |

## Project structure

```
protocol_utils.py   ErrorDetector (check codes) and DataCorruptor (channel errors)
sender.py           builds and sends packets
server.py           relays packets and injects errors
receiver.py         verifies packets
```

## Authors

Yiğit Başoğlu · Şevval Ateş
