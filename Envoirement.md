# CH552 - Guía de Uso con SDCC


## Instalación del Compilador para CH552
Siga los pasos a continuación para instalar las herramientas necesarias:

1. Instalación de Git para Windows
Descargue e instale Git para Windows desde el sitio oficial de Git.

2. Instalación de SDCC
Descargue e instale SDCC versión actualizada. Puede encontrar la última versión en la página de descargas de SDCC.

3. Instalación de MinGW
Instale MinGW, que es un conjunto de herramientas para el desarrollo de software en Windows. Puede descargar el instalador desde el sitio oficial de MinGW.

4. Instalación de WCHPTOOL
WCHPTOOL es una herramienta utilizada para la programación del CH552. Asegúrese de instalarlo correctamente.

## Configura MAKE
Recordar que para sistemas operativos  Windows es necesario agregar un paso extra y es abrir el entorno de variable -> Editar variable de entorno


```
C:\MinGW\bin
```


Busca el archivo 
<img src="https://raw.githubusercontent.com/Cesarbautista10/CH55x_SDCC_Examples/main/Images/make_file.png" alt="">
renómbralo

<img src="https://raw.githubusercontent.com/Cesarbautista10/CH55x_SDCC_Examples/main/Images/rename.png" alt="">

```
C:\MinGW\bin\make
```
<img src="https://raw.githubusercontent.com/Cesarbautista10/CH55x_SDCC_Examples/main/Images/var_env.png" alt="">
## Corriendo un programa

```Makefile
# ===================================================================================
# Project:  
# Author:  CésarBautista
# Year:     2024
# ===================================================================================         
# Type "make help" in the command line.
# ===================================================================================
# File Names
SKETCH     = main.c
TARGET     = main
INCLUDE    = src
# Microcontroller Settings
FREQ_SYS   = 16000000
XRAM_LOC   = 0x0100
XRAM_SIZE  = 0x0300
CODE_SIZE  = 0x3800
# Toolchain
CC         = sdcc
OBJCOPY    = objcopy
PACK_HEX   = packihx
# Compiler Flags
CFLAGS  = -mmcs51 --model-small --no-xinit-opt
CFLAGS += --xram-size $(XRAM_SIZE) --xram-loc $(XRAM_LOC) --code-size $(CODE_SIZE)
CFLAGS += -I$(INCLUDE) -DF_CPU=$(FREQ_SYS)
CFILES  = $(SKETCH) $(wildcard $(INCLUDE)/*.c)
RFILES  = $(CFILES:.c=.rel)
CLEAN   = rm -f *.ihx *.lk *.map *.mem *.lst *.rel *.rst *.sym *.asm *.adb
# Symbolic Targets
help:
	@echo "Use the following commands:"
	@echo "make all     compile, build, and keep all files"
	@echo "make hex     compile and build $(TARGET).hex"
	@echo "make bin     compile and build $(TARGET).bin"
	@echo "make flash   compile, build, and upload $(TARGET).bin to the device"
	@echo "make clean   remove all build files"
%.rel : %.c
	@echo "Compiling $< ..."
	@$(CC) -c $(CFLAGS) $<
$(TARGET).ihx: $(RFILES)
	@echo "Building $(TARGET).ihx ..."
	@$(CC) $(notdir $(RFILES)) $(CFLAGS) -o $(TARGET).ihx
$(TARGET).hex: $(TARGET).ihx
	@echo "Building $(TARGET).hex ..."
	@$(PACK_HEX) $(TARGET).ihx > $(TARGET).hex
$(TARGET).bin: $(TARGET).ihx
	@echo "Building $(TARGET).bin ..."
	@$(OBJCOPY) -I ihex -O binary $(TARGET).ihx $(TARGET).bin
flash: $(TARGET).bin size removetemp
	@echo "Uploading to CH55x ..."
	@$(WCHISP) $(TARGET).bin
all: $(TARGET).bin $(TARGET).hex size
hex: $(TARGET).hex size removetemp
bin: $(TARGET).bin size removetemp
bin-hex: $(TARGET).bin $(TARGET).hex size removetemp
install: flash
size:
	@echo "------------------"
	@echo "FLASH: $(shell awk '$$1 == "ROM/EPROM/FLASH"      {print $$4}' $(TARGET).mem) bytes"
	@echo "IRAM:  $(shell awk '$$1 == "Stack"           {print 248-$$10}' $(TARGET).mem) bytes"
	@echo "XRAM:  $(shell awk '$$1 == "EXTERNAL" {print $(XRAM_LOC)+$$5}' $(TARGET).mem) bytes"
	@echo "------------------"
removetemp:
	@echo "Removing temporary files ..."
	@$(CLEAN)
clean: removetemp
	@echo "Cleaning all up ..."
	@$(CLEAN)
	@rm -f $(TARGET).hex $(TARGET).bin
 
```
 


```c
// Blink an LED connected to pin 1.7
#include "src/config.h"                     // user configurations
#include "src/system.h"                     // system functions
#include "src/delay.h"                      // delay functions
#include "src/neo.h"                        // NeoPixel functions
#include "src/usb_conkbd.h"                 // USB HID consumer keyboard functions
#define LED_PIN 7
SBIT(LED, 0x90, LED_PIN);
void main() {
    // Configure pin 1.6 as GPIO output
    P1_DIR_PU &= 0x0C;
    P1_MOD_OC = P1_MOD_OC & ~(1<<LED_PIN);
    P1_DIR_PU = P1_DIR_PU |     (1<<LED_PIN);
    while (1) {
        LED = !LED;
        DLY_ms(1000);
    }
}
```

