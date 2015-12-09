  * disable tty on serial GPIO
    * Jessie / Debian 8: remove AMA0 from /boot/cmdline.txt, then sudo systemctl stop serial-getty@ttyAMA0.service and reboot
