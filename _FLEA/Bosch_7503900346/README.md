# Briefing 

## Purpose of the project

Purely education and curiousity

## Source

I found it in a flea market with broken screen for 2.500 HUF.  
I wanted to reverse-engineer some auto-industry thing, so I bought it.  
Luckily, only the touch screen is broken, the display itself works. 

## Identification

This is a car infotainment system. It's identifier is Bosch 7503900346.  
If I search for the part number, a few different car models comes up: 
- Peugeot 208 II
- Opel Corsa F Edition 2019

The strings of the memory dump reveals that even more brands are involved:
- Nissan IVI
- Suzuki
- Citroen
- Stellantis
- Vauxhall

## Platform

- Strings like `MX6Q-Nissan-A-IVI-S2-A` suggests NXP's i.MX6 platform
- U-boot is clear: `U-Boot 2013.01.01-00569-g56fca25 (Jan 11 2024 - 15:54:55)`
- `/baseint_home/work/slave/gen3-22_4S/RFS_BUILD_gen3_integration/imx6_build/bosch_bootloader`
- I can also see linux kernel booting messages

## Connectors

Viewpoint for all the pinouts listed here: 
- the blue 12-pin socket is on the top left side 
- the blue GPS antenna connector is on the bottom right side. 

### 12-pin black socket

Power and CAN is for sure, speaker things are guesses.  
I guess speakers because of the low and constant impedances.

```
     | SPK1 | SPK2 | SPK3 | SPK4 | CANL | 
+12V | SPK1 | SPK2 | SPK3 | SPK4 | CANH | GND
```

### 12-bin blue socket

Camera inputs are sure, as they have paths to the video decoder chip.  
Unknown inputs are guessed because of the high impedance. 

```
     | ???? | ???? | INP1 | INP2 | CAM1
+12V | ???? | ???? | INP1 | INP2 | CAM2 | ????
```

### 4-pin darkblue socket

Connected to the USB controller chip.  
It recognizes pendrive, but USB HID devices does not work (tried with mouse). 

```
D+ | 0V
5V | D-
```

### Other sockets

- The 4-pin blue antenna socket is GPS
- The yellow and orange antenna sockets are radios

# Turning ON

When I connect power to the black socket, it consumes 0.08A for a few seconds.  
This is probably the consumption of the SoC actively listening on the CAN bus.  
Without a valid CAN signal, it goes to sleep mode and only the TJA1055 listens.  

I guess it because the TJA1055 has an INH pin designed especially to wake up the PSU.  

Normally, the TJA1055 pulls INH up when it sees syntacically valid CAN signal.  
If I forcefully pull up that pin, it consumes 0.08A again for a few seconds,  
and then it goes to sleep mode again, with close-to-zero power consumption. 

I had no idea what CAN signal should I send, so I kept INH pulled up.  
Now, even after disconnecting the power feed, it constantly consumes 0.08A.  
I probably moved its power system to a different state, or killed the sleep mechanism.  
DON'T DO IT if you plan to use your head unit normally, but this is good for my research. 

I needed one more thing to make it turn on: feeding 12V to the blue socket too.  
With the 2 different 12V feeds and the CAN sleep mechanism disabled, it turns on. 

## Normal Currents

| current | state |
|---------|-------|
| ~0.00A | When only the CAN chip listens for valid CAN signal |
| ~0.09A | When the CAN chip wakes up the CPU to parse CAN signals |
| ~0.60A | When the system wakes up, but the screen is still OFF |
| ~1.00A | With screen ON |

# Destroying

During reverse engineering we can make mistakes. I will collect my ones here.

## Connecting the screen board reversed

Only the casing protects against connecting the screen PCB reversed, the connector itself does not.  
Doing that will result in ~2.62A power consumption, and destroys the bluetooth SoC in seconds.  
The damaged chip increases the power consumption with 0.8A, and converts it to heat.  
The radio tolerates it and the system starts up normally, so the issue can remain hidden.  
I "solved" it by cutting the 3.3V power wire of the bluetooth module on the screen PCB.  
The system does not detect the absence of the chip, and starts up normally. 

# Analysis

## BOM

| Board | Brand | Chip | Function | 
|-------|-------|------|----------|
| main | NXP | MCIMX6U6AVM08AD | Main System SoC |
| main | NXP | D70F3554M1 | LQFP144, probably Renesas V850 |
| main | Micron | D9SHJ | 2x DDR3 SDRAM for the SoC |
| main | Winbond | 25Q32BVSAG | Flash for the SoC |
| main | Samsung | KLM8G1GEUP | eMMC for the SoC |
| main | NXP | TJA1055 | CAN Transceiver | 
| main | ST | STA8089 | GPS Receiver | 
| main | Winbond | 25Q16JVSAQ | Flash for the GPS |
| main | Analog | ADV7182A | SDTV Video Decoder | 
| main | Analog | 16984RA | USB Power Controller | 
| main | TI | TPS43300A | Buck Converter |
| main | TI | 2901AVQ | Differential Comparator | 
| radio | ST | STA662 | Radio SoC & tuner controller | 
| radio | ST | STA610 | 2x AM/FM/HD/DRM/DAB tuner | 
| radio | Winbond | 25Q32BVSAG | Flash for the radio SoC |
| radio | Winbond | W9812G6JB | SDRAM for the radio SoC | 
| radio | Analog | MAX20084BA | i2c-controlled dual-antenna PSU | 
| radio | TI | PCM1808 | Stereo Audio ADC | 
| radio | TI | PCM1681 | 8-channel Audio DAC |
| radio | ST | 258WY | Dual Operational Amplifier | 
| radio | ST | 33079Y | 2x Quad Operational Amplifier | 
| radio | Infineon | TLF4277E | Voltage Regulator |
| screen | Atmel | MXT1067TD | Touchscreen Controller |
| screen | Alps | UGKZ7A2001A | Bluetooth Module | 
| screen | ROHM | SP8K32 | 4V Drive MOSFET |
| screen | ROHM | BD81A34EFV | 4ch white LED driver | 

## SPI Flash

I found 3 different SPI flash chips:

| Board | Brand | Chip | Location | MD5 of dump | 
|-------|-------|------|----------|-------------| 
| Amp | Winbond | 25Q16JVSAQ | Next to the GPS chip | `cfc989fce02f5c4cef189d59134a5ffd` | 
| Amp | Winbond | 25Q32BVSAG | Under the main SoC | `3c30da95d9f3b2e6086e9e7f04686464` |
| Radio | Winbond | 25Q32BVSAG | Under the radio SoC | `cf4c1902febae099b2bd31ab285c429c` | 

I am afraid it wouldn't be legal to upload the dumps, but I share my observations...

### GPS flash

To dump it, I had to ground the GPS chip in reset, by grounding some of its pins.  
There are a lot of strings, but looks scrambled: `ejeRdetcorC c ss rroeteddetc no`  
To make them readable, you need to reverse the byte order in 32-bit blocks. 

This python script can do the job:
```python
with open("W25Q16JVSAG_amp_gps.dump", "rb") as f:
    data = f.read()

swapped = b"".join(
    data[i:i+4][::-1]
    for i in range(0, len(data), 4)
)

with open("gps_swapped.bin", "wb") as f:
    f.write(swapped)
```

Then you can see a lot of GPS-related things:
- `TeseoIII_Bootloader_SQI_v2.0.0`
- `GPSAPP_2.2.1.4_ARM`
- `BINIMG_4.5.5.5_ARM`
- `[TD][C] Galileo switch Sat %d, %d, %d, %d, %d`
- `[TD][T] GLONASS UTC Correction Sat, %d, %d, %d`
- `NMEA raw output Process`
- `[nmea][start] Error creating OS raw_out_task`

### Main SoC flash

As the main SoC is BGA and there are no testpoints, I had no idea how to keep it in reset.  
Finally I decided to de-solder only the VCC pin of the flash, so it does not feed back the SoC.  
It works for reading, but not for writing, because the WP pin is in short with VCC.  
If you pull the WP high, that will also feed back the SoC, so turn WP on.

This is where the U-Boot lives with these parameters: 
- `bootcmd=run gen3boot;`
- `bootdelay=1`
- `baudrate=115200`
- `ethprime=FEC`
- `loadaddr=0x10800000`
- `dtbaddr=0x11fe0000`
- `bootargs console=${console},${baudrate} root=${mmcroot} ${cpucount} printk.time=1 ${xtargs} ${vmalloc} consoleblank=0 lpj=7905280 oops=panic panic=1`

A boot logo file is also referenced here:  
`/opt/bosch/psa_rcc_mw/image/Welcome_Vauxhall.bmp`

It mentions linux, but the actual linux image is not here.  
Probably this is just a pretty complex boot system, and the actual OS image is on the eMMC. 

We also have a few certificate-related things, probably related to the secure boot: 
- `https://25.mcg.escrypt.com/crl?id=c2b744e5a63cd18382df33e82177387d3adb27a30`
- `PSA RCC HAB SOP1 CA0`

### Radio flash

Surprisingly complex for a radio firmware. 

Mentions `OS21` lots of times, and hardcoded linux-style device names, like: 
- `/dev/i2c_tda7801a`
- `/dev/i2c_tda7801b`
- `/dev/i2c_tda7569`
- `/dev/i2c_uda1338h`
- `/dev/i2c_bosch`

The strings also tells us the boot procedure: 
- `OSAL_s32Boot init COM ...`
- `OSAL_s32Boot init GPIO ...`
- `OSAL_s32Boot ...`
- `DMA initialization ...`
- `OSAL_s32Boot init SPI ...`
- `OSAL_s32Boot init driver ...`
- `OSAL_s32Boot init ACA ...`
- `OSAL_s32Boot init I2C ...`
- `OSAL_s32Boot init AUDIO IO ...`
- `OSAL_s32Boot init SSI ...`
- `OSAL_s32Boot init FFS ...`
- `OSAL_s32Boot init OSRemoteTrace ...`
- `OSAL_s32Boot init TunerDev ...`
- `OSAL_s32Boot init IPBUSDEV ...`
- `OSAL_s32Boot init AMFM_AUD_DEV ...`
- `OSAL_s32Boot init DABDEV ...`
- `OSAL_s32Boot init application ...`
- `OSAL_s32Boot init api handler ...`
- `OSAL_s32Boot init tigerware ...`
- `OSAL_s32Boot init stream decoder ...`
- `OSAL_s32Boot init done!`

An SQLite database also resides in this flash chip:
- `SELECT count(*) FROM dab_region WHERE dab_filter(e)`
- `SELECT count(*) FROM dab_ensemble WHERE version=255`
- `SELECT count(*) FROM dab_ensemble WHERE dab_filter(o)`
- `SELECT count(*) FROM dab_service WHERE dab_filter(e)`
- `SELECT count(*) FROM dab_service_component WHERE dab_filter(e)`

It even has pretty complex SQL queries and custom SQL functions, like:
```sql
CREATE TEMP VIEW dab_ensemble_f0 AS SELECT *,dab_filter(o) as f0FROM dab_ensemble WHERE dab_filter(o);
CREATE TEMP VIEW dab_ensemble_frequency_f0 AS SELECT * FROM dab_ensemble_frequency WHERE dab_filter(e);
CREATE TEMP VIEW dab_service_f0 AS SELECT *,dab_filter(o) as f0 FROM dab_service WHERE dab_filter(e) AND dab_filter(o);
CREATE TEMP VIEW dab_service_component_f0 AS SELECT *,dab_filter(0,e,o) as f0 FROM dab_service_component WHERE dab_filter(e) AND dab_filter(o);
CREATE TEMP VIEW dab_ensemble_f1 AS SELECT *,dab_filter(1,o) as f1 FROM dab_ensemble WHERE dab_filter(1,o);
CREATE TEMP VIEW dab_service_f1 AS SELECT *,dab_filter(1,e,o) as f1 FROM dab_service WHERE dab_filter(1,e,o);
CREATE TEMP VIEW dab_service_component_f1 AS SELECT *,dab_filter(1,e,o) as f1 FROM dab_service_component WHERE dab_filter(1,e,o) AND dab_filter(1,s);
CREATE TEMP VIEW dab_user_app_information_f0 AS SELECT * FROM dab_user_app_information WHERE dab_filter(0,e,c);
CREATE TEMP VIEW dab_fig_0_6_f0 AS SELECT * FROM dab_fig_0_6;
```
