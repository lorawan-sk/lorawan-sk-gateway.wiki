# Overview

## Sending data from RF to Cloud
LoRa RF module from HopeRF (RFM96W) -(spi)> ATMEGA328P -(serial)> RaspberryPI -(python)> SQLite -(json/http post)> cloud API -(python?)> MongoDB (or MariaDB)

## Receiving data from Cloud
Python libs for HTTP GET / JSON API to cloud service