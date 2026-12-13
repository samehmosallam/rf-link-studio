# RF Link Studio

Half-duplex digital wireless data link using ASK/OOK at 433 MHz. Two ESP32 nodes, STX882 transmitters and SRX882 receivers, and a Flutter Android app that talks to a node over Bluetooth LE.

**Course:** Digital Communication, supervisor Dr. Walid Raslan, Delta University for Science and Technology.

## Team

| Name | ID |
| --- | --- |
| Sameh Osama | 1231534 |
| Ahmed Yasser | 1231454 |
| Saeed Eleraqi | 1231515 |
| Osama Othman | 1231837 |
| Mahmoud Asl | 1231838 |
| Muhammad Mahmoud | 1231163 |

## How it works

1. Phone A sends data to ESP32 A over Bluetooth LE.
2. The firmware packs the data into packets and transmits them with the STX882 transmitter at 433 MHz.
3. The SRX882 receiver on the other node picks up the signal.
4. ESP32 B processes the packet, and phone B reads it over Bluetooth LE.

The link is half-duplex: data travels in one direction at a time.

## App features

- Binary payload.
- Decimal input: 0-255 converted to 8 bits.
- PCM: 8 samples of a sine/cosine wave.
- Packet analysis: sent, received, lost, delivery rate, bit error rate.
- Packet transmission simulation.
- EN/AR toggle.

## Limits

- The OOK graph is a theoretical teaching simulation, not a measurement.
- There is no calibrated RF strength measurement.
- Confirming delivery or a CRC depends on the firmware.

## Links

- Live site: https://samehmosallam.github.io/rf-link-studio/
- Android app: https://github.com/samehmosallam/rf-link-studio/releases/latest/download/rf-link-studio-v1.0.apk
