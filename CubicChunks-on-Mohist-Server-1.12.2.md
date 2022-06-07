# Important information

this is a guide on how to get CubicChunks running on Mohist 1.12.2 [last updated: 02-Feb-2022]

:warning: notice! <ins>**Mohist, and its use with the Cubic Chunks mod, is _not_ officially supported by the CubicChunks Team as Cubic Chunks is a Forge only mod.**</ins>There are people who choose to use them together but you do so at your own risk. Problems should be reported to [Mohist issue tracker](https://github.com/MohistMC/Mohist/issues/new/choose) or [Mohist Discord](https://github.com/MohistMC). You can report them to the Cubic Chunks team as well if you wish but make it clear that you are using Mohist, and know that there is **no expectation of support by the Cubic Chunks Team**. 

---
[Mohist](https://mohistmc.com/) is a hybrid Forge server that implements Spigot, Bukkit API, and some miscellaneous Paper patches.
The advantage of it is that you can use Spigot, Bukkit plugins along with Forge mods in exchange for minor incompatibilities.
> At the time of writing, Mohist 1.12.2 is known to be used by BuildTheEarth servers that utilize cubic chunks but have some minor issues. Keep in mind, however, that BTE servers with the exception of CubicChunks and a couple of utility mods are simply just creative build servers with vanilla blocks. It's highly recommended to use a Forge server instead if you can.

---
##### Table of Content:
<!--toc-start-->
* **[Server Installation](#Server-Installation)**
   * [Download](#Download)
   * [Installation](#Installation)
   * [Adding in your World](#Adding-in-your-World)
* **[Important Fixes](#Important-Fixes)**
  * [Mohist settings](#Mohist-settings)
  * [CubicChunks Settings](#CubicChunks-Settings)
* **[Tested Versions](#Tested-Versions)**
  * [Mohist Versions](#Mohist-Versions)
  * [CubicChunks Versions](#CubicChunks-Versions)
* **[Mods & Plugins Compatibility](#Mods--Plugins-Compatibility)**
  * [Plugins Compatibility](#Plugins-Compatibility)
  * [Mods Compatibility](#Mods-Compatibility)
* **[Vanilla and Bedrock guide](#Vanilla-and-Bedrock-guide)**
* **[Miscellaneous Info](#Miscellaneous-Info)**
<!--toc-end-->

---
## Server Installation
### Download

##### Getting Mohist:
You can get Mohist from [Mohist Website](https://mohistmc.com/) or alternatively from their build server [here](https://ci.codemc.io/job/MohistMC/job/Mohist-1.12.2/).
If you are unsure which version you should use, check out the [Tested Versions](#Tested-Versions).

##### Getting CubicChunks and CubicWorldGen:
You can download the mods from [CC Discord](https://discord.com/invite/kMfWg9m) or their respective CurseForge pages, but the most up-to-date versions should be available mostly on Discord. If you are unsure of which version you should use, check out the [Tested Versions](#Tested-Versions) section.

[CurseForge CC](https://www.curseforge.com/minecraft/mc-mods/opencubicchunks) 

[CurseForge CWG](https://www.curseforge.com/minecraft/mc-mods/cubicworldgen)


### Installation
after you download the Mohist server file, rename it to `server.jar` for sake of convenience and then create a folder for the server and move it there.
Then create a server start script for your platform and put it into the same folder: (don't forget to adjust your minimum and maximum allocated ram if you need).

for Windows create `start.bat` file with:

```
java -Xms128M -Xmx4G -jar server.jar
pause
```

for Linux create `start.sh` file with:

```
#!/bin/sh
cd "$(dirname "$(readlink -fn "$0")")"
java -Xms128M -Xmx4G -jar server.jar
```

for macOS create `start.command` file with:

```
#!/bin/sh
cd "$( dirname "$0" )"
java -Xms128M -Xmx4G -jar server.jar
```
> Additionally for Mac and Linux you might need to make the script executable. You can learn how to do that [here](https://askubuntu.com/questions/229589/how-to-make-a-file-e-g-a-sh-script-executable-so-it-can-be-run-from-a-termi).
To get things running, will need to tweak [some settings](#Important-Fixes) after installation in the Mohist server and Cubic Chunks mod.

## Custom Java 8 fix
Mohist 1.12.2 seems to need to use custom Java 8 on macOS and possibly Linux. After you launch the server start script, you might get a write error like this:
```
Unsupported Java version, please use java 8 and read the message!
Do you want to use and download Java 8 automatically ? This java will only be used by the server and not your system. Type yes or no.
yes
[MOHIST] Downloading Java 8 for Mac system. Please wait !
Downloading file: java.zip Size: 36.849247MB
File java.zip download completed
[!] Mohist is running with custom Java 8 - Mac | Java Command - [/Users/mac/Desktop/mohist_server folder/CustomJAVA/bin/java, -jar, -Xmx4G, mohist-1.12.2-309-server.jar, launchedWithCustomJava8]
Exception in thread "main" java.io.IOException: Cannot run program "/Users/mac/Desktop/mohist_server folder/CustomJAVA/bin/java" (in directory "/Users/mac/Desktop/mohist_server"): error=13, Permission denied
```
This can be easily fixed by chmod recursively the CustomJava folder to 755. To do this, please follow these steps:
1. open Terminal application
2. type in: `chmod -R 755`
3. add one space
4. drag CustomJAVA folder into the Terminal window
5. press enter
6. run the server start script again


---
## Important Fixes

#### Mohist settings
to fix the frozen mobs and glitching falling entities, go to `/mohist-config/mohist.yml` and set:

_(note: In versions between #292-#263, this option was completely removed. In builds older than #263, this option can be found in `/mohist-config/entity.yml` instead.)_
 
```
skip-activation-range: true
``` 


#### CubicChunks settings
If you want vanilla clients to be able to connect to the Mohist server with CubicChunks, you need to set the following in in `/config/cubicchunks.cfg`:
   
```
B:allowVanillaClients=true
``` 
---
## Tested Versions
This section recommends which versions of Mohist and Cubicchunks you should be using based on reports.<p>(at the time just reports from a couple of dudes running BTE servers lol.)

#### Mohist Versions
Recommended tested and working versions of Mohist 1.12.2 are `#297` and newer. (BTE servers are currently using `#297`) 
>note: If your server is part of BungeeCord network, make sure you have Mohist version #193 or newer, otherwise, the vanilla clients won't be able to connect.
#### Cubicchunks versions
tested: #1224. 
You can try the newer versions and report here.

#### CubicWorldGen versions
tested: #159. 
You can try the newer versions and report here.

---
## Mods & Plugins Compatibility
#### Plugins Compatibility
<details><summary>Plugin List:</summary>

> Considering how old Minecraft 1.12.2 is, some of the plugin developers dropped support for 1.12.2. There are some very commonly used plugins that are stuck on certain versions. There are also some issues with Mohist, in some cases, a version of the plugin that works on 1.12.2 Spigot/Paper might not work on Mohist.
> I will list these plugins here. I hope this will help you save time.
(If something was fixed, or you found a solution, please contribute)

### newer version of plugins that doesn't work only on Mohist:
- PlaceholderAPI 2.10.9 - some PAPI expansions are broken on 2.10.10 [link](https://github.com/MohistMC/Mohist/issues/1696).
- ProtocolLib 4.5.1 - 4.6.0+ is giving errors, breaks VentureChat and others, more testing needed [link](https://github.com/MohistMC/Mohist/issues/1696).
### dropped support for 1.12.2:
- VAULT 1.6.7 (Spigot release) - higher versions dropped support for 1.12. - [link](https://www.spigotmc.org/resources/vault.34315/update?update=244458).
- SKRIPT 2 5.3/2.6.x - higher versions will drop support for 1.12. [link](https://github.com/SkriptLang/Skript/releases/tag/2.5.3).
- DeluxeMenu 1.13.3 - requires java 11 or higher (we use java 8) - [link](https://www.spigotmc.org/resources/deluxemenus.11734/update?update=436114).
- BannerMaker 1.9.0 - higher versions dropped support for 1.12.2  [link](https://www.spigotmc.org/resources/bannermaker.4380/update?update=250169).
- SKBee 1.10.2 - higher versions dropped support for 1.12 [link](https://www.spigotmc.org/resources/skbee-skript-addon.75839/update?update=384521).




</details>

#### Mods Compatibility
<details><summary>Mod List:</summary>

```
TODO
```

Compatibility report in CC issue tracker does apply:
https://github.com/OpenCubicChunks/CubicChunks/issues/448

</details>

## Vanilla and Bedrock guide

[Vanilla and Bedrock setup guide](https://gist.github.com/DaMatrix/ed9f4ae4b93f419da10ed81b6cbf9c52)


## Miscellaneous Info and Notes for this Page
- **Adding in your World** section needs to be written, explain how to change `level-type` in `server.properties` in case you want to move the existing world with different level-type to the server, etc.