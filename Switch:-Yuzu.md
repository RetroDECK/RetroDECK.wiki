# Yuzu

## Where do I add the BIOS files?
Yuzu needs the key files `prod.keys`, `title.keys` and the firmware files in the following directories:   
  
Yuzu keys: `~/retrodeck/bios/switch/keys`   
Yuzu firmware: `~/retrodeck/bios/switch/registered`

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

You can find a complete guide in the [Yuzu official wiki](https://yuzu-emu.org/help/quickstart/#downloading-and-installing-yuzu) on how to extract the BIOS from your Switch.

## How do I install DLC and Updates? 

Requirements: Patch or DLC files 
NOTE: On the Steam Deck this is easier to do in Desktop Mode. 

1. Open up Yuzu inside `RetroDECK Configurator` by pressing `Open Emulator` - `Yuzu`. 
2. Press `File` - `Install Files to NAND`
3. Find a DLC or Patch file from the file browser and press `Open`
4. This will install the DLC or Patch file into the games NAND folder inside of Yuzu. 
5. Repeat step 2 to 3 for every file you need to install. 