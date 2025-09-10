Welcome to the LFC---Analisador-Lexico wiki!

this is out platformio.ini:
```; PlatformIO Project Configuration File
;
;   Build options: build flags, source filter``
;   Upload options: custom upload port, speed and extra flags
;   Library options: dependencies, extra library storages
;   Advanced options: extra scripting
;
; Please visit documentation for the other options and examples
; https://docs.platformio.org/page/projectconf.html

[env:uno]
platform = atmelavr
board = uno

build_flags = 
    -mmcu=atmega328p
    -nostartfiles
    -nodefaultlibs
    -nostdlib

build_unflags = -flto

; Optional: specify upload port
; upload_port = /dev/ttyUSB0
```