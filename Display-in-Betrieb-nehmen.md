1. In die Datei /boot/config.txt diese Zeile eintragen:  
    `dtparam=spi=on`

2. Anschliessend das Kernmodul für das Display laden:  
    `$ sudo modprobe fbtft dma`  
    `$ sudo modprobe fbtft_device name=rpi-display rotate=90 speed=10000000 gpios=reset:5,backlight:12,dc:6`

3. Xterminal installieren:  
    `$ sudo apt-get install xterm`

4. XServer starten:  
    `$ FRAMEBUFFER=/dev/fb1 startx&`  
    `$ xterm&`

