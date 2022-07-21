In order to make some emulators working correctly sometimes BIOS are needed.
Generally the bios files should be put in `~/retrodeck/bios`.

## Libretro (RetroArch) emulators
Some cores they may need some bioses files, here are some of them, if you find more I can add them to this wiki.
However the extended information can be found on the [official libretro documentation](https://docs.libretro.com/guides/bios/), just search for your core.

[SegaCD](https://docs.libretro.com/library/genesis_plus_gx/#bios)
```
bios_CD_E.bin
bios_CD_U.bin
bios_CD_J.bin
```

[Sega Saturn](https://docs.libretro.com/library/beetle_saturn/#bios)
```
sega_101.bin
mpr-17933.bin
mpr-18811-mx.ic1*
mpr-19367-mx.ic1*
```
*only required for a specific game

[PPSSPP](https://docs.libretro.com/library/ppsspp/)<br/>
Starting from v0.5.0b Everything is already prepared, however you don't like PPSSPP's replacement fonts?<br/>
You can place the original PSP fonts in `system/PPSSPP/flash0/font`


[MSX / SVI / ColecoVision / SG-1000](https://docs.libretro.com/library/bluemsx/#bios)<br/>
Content of [blueMSXv282full.zip](http://bluemsx.msxblue.com/download.html).<br/>
Not the zip itself, its contents must be extracted in `~/retrodeck/bios` folder, more info [here](https://docs.libretro.com/library/bluemsx/#bios).
Starting from v0.5.0b this is automatically provided.

## Yuzu (Switch)
Yuzu needs some files to work, the key files `prod.keys`, `title.keys` and the firmware files in the following directories:   
  
Yuzu keys: `~/retrodeck/bios/yuzu/keys`   
Yuzu firmware: `~/retrodeck/bios/yuzu/registered`

So basically a directory tree example is:
```
~/retrodeck/bios/switch
├── keys
│   ├── prod.keys
│   └── title.keys
└── registered
    ├── 02259fd41066eddbc64e0fdd217d9d2f.nca
    ├── 02582a2cd46cc226ce72c8a52504cd97.nca
    ├── 02b1dd519a6df4de1b11871851d328a1.nca
    ├── 0319d27ebdc4f4556b0ca948e2ccc081.nca
    ├── 0450e376470f98b8a8a065787cfa410a.nca
    ├── other 217 files...
    ├── 06e8137a42e5dc2bbb938d49e3bc8759.nca
    ├── fce10ab27f4646b2ef9c8e1b13aba21e.nca
    └── fd0d23003ea5602c24ac4e41101c16fd.nca
```

You can find a complete guide in the [Yuzu official wiki](https://yuzu-emu.org/help/quickstart/#downloading-and-installing-yuzu).

## XEMU (Xbox)
**NOTE:** the said configuration will be availble after 0.5.0b, however you can bend these instructions to make it work by configuring the emulator manually with the needed files below.

These files must be placed with the correct name in the given folders:
```
~/retrodeck/bios/mcpx_1.0.bin'
~/retrodeck/bios/Complex.bin'
~/retrodeck/saves/xbox-eeprom.bin'
[OPTIONAL] ~/retrodeck/bios/xbox_hdd.qcow2'
```
The hard disk is optional as RetroDECK already provides a pre-built 8G Xbox HDD image, free of any copyrighted content, and only containing a dummy dashboard.
So if you want to the complete experience you have to provide your own.

Usually those files are dumped/found as:
```
mcpx_1.0.bin
Complex.bin -> Complex_4627v1.03.bin or Complex_4627.bin
xbox-eeprom.bin -> eeprom.bin
xbox_hdd.qcow2 -> xbox_harddisk-D4920.qcow2
```
So don't forget to rename them for the RetroDECK standards.

## PICO-8
(only in `cooker` branch)<br/>
Pico-8 it's not freeware hence it cannot be included with RetroDECK, however it's supported:
- download PICO-8 for `Linux 64-bit` from the [official website](https://www.lexaloffle.com/games.php?page=updates)
- extract it somwehere
- copy the content of the pico-8 folder into `~/retrodeck/bios/pico-8/`

## MelonDS (Standalone), (NDS)
(only in `cooker` branch)<br/>
MelonDS by default needs those files:<br/>
- `~/retrodeck/bios/bios9.bin`<br/>
- `~/retrodeck/bios/bios7.bin`<br/>
- `~/retrodeck/bios/firmware.bin`

However there is a setting to disable the need of these files by going to: `Tools` -> `Start MelonDS` -> `Yes` -> `Config` -> `Emu settings` -> `DS-mode` and removing the check on `Use external BIOS/firmware files`.
Please be advised that this operation may prevent the games from running correctly.

## PCSX2 (Standalone), (PS2)
- `~/retrodeck/bios/scph10000.bin`

## RPCS3 (PS3)
- Download the [latest PlayStation 3 firmware](https://www.playstation.com/en-us/support/hardware/ps3/system-software/).
- `Tools` -> `Start RPCS3` -> `File` -> `Install Firmware`.

For more information on how to load the games check the [official quickstart guide](https://rpcs3.net/quickstart).