14 bytes long packet, numbering from left

  * byte 0, 1, 2, 3: serial (32 bit unsigned int (https://www.arduino.cc/en/Reference/UnsignedLong)) - assigned serial to the sensor (like assigning public IPv4 adderesses)
  * byte 4, 5: key (2 ascii chars) - type of data being metered (temperature, humidity...) - predefined hashtable for the cloud service
  * byte 6, 7, 8, 9: value (32bit float) - value of the metered data (-11.2 degrees centigrate)
  * byte 10, 11, 12, 13: custom reserved (4 ascii chars) - any additional data in the packet