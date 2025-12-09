# Themida-Imports-Deobfuscator

Themida-Imports-Deobfuscator is a program that allows you to deobfuscate imports, it rebuilds IAT and then patches all obfuscated calls, all you have to do is dump the program itself (Supports only x64).

This project is based on this repository, thanks to the author: https://github.com/colby57/VMP-Imports-Deobfuscator

Tested on versions: 2.x

![](Images/result.png)

## Before
![](Images/before.png) 

## After
![](Images/after.png)

## Usage

-p: required.
Usage: Themida-Imports-Deobfuscator [options]

Optional arguments:
-h --help       shows help message and exits
-v --version    prints version information and exits
-p --pid        Target process name [required]
-m --module     Target module name [default: ""]
-i --iat        Section that is used to storage new IAT, it maybe destroy vmp code [default: ".rdata"]
```

Example usage:
```
Themida-Imports-Deobfuscator -p 3135 -m "sample.dll" -i ".sec0"
```

## Credits
- github.com/colby57
- github.com/woxihuannisja
- github.com/unicorn-engine/unicorn
- github.com/DarthTon/Blackbone
- github.com/archercreat/vmpfix
- github.com/zyantific/zydis


## TODO
- 32-bit support

