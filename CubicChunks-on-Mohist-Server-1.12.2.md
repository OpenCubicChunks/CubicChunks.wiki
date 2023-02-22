# Important information

this is a guide on how to get CubicChunks running on Mohist 1.12.2 [last updated: 21-Feb-2023]

:warning: notice! <ins>**Mohist, and its use with the Cubic Chunks mod, is _not_ officially supported by the CubicChunks Team as Cubic Chunks is a Forge only mod.**</ins>There are people who choose to use them together but you do so at your own risk. Problems should be reported to [Mohist issue tracker](https://github.com/MohistMC/Mohist/issues/new/choose) or [Mohist Discord](https://github.com/MohistMC). You can report them to the Cubic Chunks team as well if you wish but make it clear that you are using Mohist, and know that there is **no expectation of support by the Cubic Chunks Team**. 

---
[Mohist](https://mohistmc.com/) is a hybrid Forge server that implements Spigot, Bukkit API, and some miscellaneous Paper patches.
The advantage of it is that you can use Spigot and Bukkit plugins along with Forge mods in exchange for some incompatibilities and instability.

> Mohist 1.12.2 is used by BuildTheEarth community to run creative build servers utilizing Cubic Chunks. With the exception of Cubic Chunks and a couple of utility mods, the servers are vanilla. It's highly recommended to use a Forge server instead, especially for survival and heavily modded servers that are not in dire need of plugins.

---
##### Table of Content:
<!--toc-start-->
* **[Server Installation](#Server-Installation)**
   * [Download](#Download)
   * [Installation](#Installation)
   * [Creating Cubic Chunks World](#Creating-Cubic-Chunks-World)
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
After you downloaded the Mohist server file, rename it to `server.jar` for sake of convenience, and then create a folder for the server and move it there.
Then create a server start script for your platform and put it into the same folder: (don't forget to adjust your minimum and maximum allocated ram if you need).

### Creating Cubic Chunks World

To use the Cubic Chunks world format on your server, you will need to do some changes to `server.properties`:

1. Add your world's folder name to `level-name=` in case you want to add already existing world.

2. Change level type:
   - Set `level-type=CustomCubic` if you using the default Cubic Chunks world format.
   - Set `level-type=EarthCubic` if you using one of these world generators:<br>
      - [Terra++](https://www.curseforge.com/minecraft/mc-mods/terraplusplus) (better and maintained fork of terra121)
      - [Terra121](https://www.curseforge.com/minecraft/mc-mods/terra-1-to-1-minecraft-world-project/files)

3. Set `max-build-height=1073741824` needed to make things work properly.

4. (optional) to limit player build height/depth limit inside world file settings:
<br>   _(Changing this will only make the blocks inaccessible, but it won't prevent them from being generated.)_
<br>:warning: _(Values not in integer multiples of 16 may cause unintended behavior.)_

   - when generating a new world:
      - change `defaultMaxHeight` and `defaultMinHeight` values in `yourserverfolder/config/cubicchunks.cfg`
   - for the already existing world: 
      - use NBTExplorer program to edit `maxHeight:`  `minHeight:` values in `/yourworldfolder/data/cubicChunksData.dat`




<details closed>
<summary>examples:</summary>

in `cubichunks.config`:
```cfg
    # World max height. Values that are not an integer multiple of 16 may cause unintended behavior
    # Min: 16
    # Max: 2147479552
    I:defaultMaxHeight=3071

    # World min height. Values that are not an integer multiple of 16 may cause unintended behavior
    # Min: -2147479552
    # Max: 0
    I:defaultMinHeight=-256
```
</details>

---
### creating Startup Script

<details closed>
<summary>for Windows:</summary>

create `start.bat` file with:
```
java -Xms128M -Xmx4G -jar server.jar
pause
```
</details>

<details closed>
<summary>for Linux:</summary>

create `start.sh` file with:
```
#!/bin/sh
cd "$(dirname "$(readlink -fn "$0")")"
java -Xms128M -Xmx4G -jar server.jar
```
</details>

<details closed>
<summary>for macOS:</summary>

create `start.command` file with:
```
#!/bin/sh
cd "$( dirname "$0" )"
java -Xms128M -Xmx4G -jar server.jar
```
> Additionally for Mac and Linux you might need to make the script executable. You can learn how to do that [here](https://askubuntu.com/questions/229589/how-to-make-a-file-e-g-a-sh-script-executable-so-it-can-be-run-from-a-termi).
</details>

### Custom Java 8 fix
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
This section recommends which versions of Mohist and Cubicchunks you should be using based on reports by BuildTheEarth.<p>(at the time this is just reports from a few people running BTE creative servers lol.)

#### Mohist Versions
Recommended tested and working versions of Mohist 1.12.2 are `#297` and newer. (BTE servers are currently using `#320`)
>note: If your server is part of the BungeeCord network, make sure you have Mohist version #193 or newer, otherwise, the vanilla clients won't be able to connect.

#### Cubic Chunks versions
tested and recommended: #1257. 
You can try the newer versions and report here.

#### Cubic World Gen versions
tested and recommended: #169.
You can try the newer versions and report here.

---
## Mods & Plugins Compatibility
#### Plugins Compatibility
<details><summary>Plugin List:</summary>

> Some of the very commonly used plugins dropped support for 1.12.2. There are also some Mohist-specific issues where in some cases, a version of the plugin that works on 1.12.2 Spigot/Paper might not work on Mohist. Mohist 1.12.2 is also on End of Life support.
> I hope a list of such plugins will help you save time when troubleshooting. (If something was fixed/updated, or you found a solution, please contribute!)

### newer version of plugins that don't work only on Mohist:
- PlaceholderAPI 2.10.9 - some PAPI expansions are broken on 2.10.10. New versions should be tested. [link](https://github.com/MohistMC/Mohist/issues/1696).
- ProtocolLib 4.5.1 - 4.6.0+ is giving errors, breaking VentureChat and possibly some other plugins. More testing is needed. [link](https://github.com/MohistMC/Mohist/issues/1696).

### dropped support for 1.12.2:
- VAULT 1.6.7 (Spigot page release) - higher versions dropped support for 1.12. - [link](https://www.spigotmc.org/resources/vault.34315/update?update=244458).
- Vault 1.5.6 (Bukkit page release) - older version in case of incompatibilities. - [link](https://dev.bukkit.org/projects/vault/files/894359).
- SKRIPT 2 5.3/2.6.x - higher versions will drop support for 1.12. 2.6.x recommended [link](https://github.com/SkriptLang/Skript/releases/).
- BannerMaker 1.9.0 - higher versions dropped support for 1.12.2  [link](https://www.spigotmc.org/resources/bannermaker.4380/update?update=250169).
- SKBee 1.10.2 - higher versions dropped support for 1.12 [link](https://www.spigotmc.org/resources/skbee-skript-addon.75839/update?update=384521).

### Java version
- DeluxeMenu 1.13.3 - 1.13.4+ requires java 11 or higher (we use java 8) - [link](https://www.spigotmc.org/resources/deluxemenus.11734/update?update=436114).

</details>

#### Mods Compatibility
<details><summary>Mod List:</summary>

For mod compatibility, please see the Compatibility report on issue tracker:
https://github.com/OpenCubicChunks/CubicChunks/issues/448

</details>

## Vanilla and Bedrock guide

[Vanilla and Bedrock setup guide](https://gist.github.com/DaMatrix/ed9f4ae4b93f419da10ed81b6cbf9c52)

## Miscellaneous Info and Notes for this Page
- **Adding in your World** section needs to be written, explain how to change `level-type` in `server.properties` in case you want to move the existing world with different level-type to the server, etc.