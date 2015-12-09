# Protocol

The very simplistic protocol using serial interface between ATMEGA385P and RPI:

baud: 115200bps

piece of data (string):

`
<rf packet payload in hex>|packet rssi(int)\n
`

For rf packet payload format see [[rf_packet_format]]