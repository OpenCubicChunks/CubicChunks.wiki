# Important information

this is a guide on how to get CubicChunks running on Mohist 1.12.2 [last updated: 01-Jun-2021]

:warning: notice! <ins>**Mohist, and its use with the Cubic Chunks mod, is _not_ officially supported by the CubicChunks Team as Cubic Chunks is a Forge only mod.**</ins>There are people who choose to use them together but you do so at your own risk. Problems should be reported to [Mohist issue tracker](https://github.com/MohistMC/Mohist/issues/new/choose) or [Mohist Discord](https://github.com/MohistMC). You can report them to the Cubic Chunks team as well if you wish but make it clear that you are using Mohist, and know that there is no expectation of support. 

---
[Mohist](https://mohistmc.com/) is a hybrid Forge server that implements Spigot, Bukkit API, and some miscellaneous Paper patches.
The advantage of it is that you can use Spigot, Bukkit plugins along with Forge mods in exchange for minor incompatibilities.
> At the time of writing, Mohist 1.12.2 is vastly used by BuildTheEarth servers with minor issues. Keep in mind, however, that BTE servers with the exception of CubicChunks and a couple of utility mods are vanilla creative servers. It's highly recommended to use a Forge server instead.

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
You can download the mods from [CC Discord](https://discord.com/invite/kMfWg9m) or their respective CurseForge pages, but the most up-to-date versions should be available mostly on Discord. If you are unsure of which version you should use, check out the [Tested Versions](#Tested-Versions).

[CurseForge CC](https://www.curseforge.com/minecraft/mc-mods/opencubicchunks) 

[CurseForge CWG](https://www.curseforge.com/minecraft/mc-mods/cubicworldgen)


### Installation
after you download your binary file, rename it to `server.jar` for sake of convenience. and put it into a folder for your server.
then create a launch script for your platform and put it into the same folder: (don't forget to change your minimum and maximum allocated ram for your needs).

for Windows: `create launch.bat`:

```
java -Xms128M -Xmx4G -jar server.jar
pause
```

for Linux: `launch.sh`:

```
#!/bin/sh
cd "$(dirname "$(readlink -fn "$0")")"
java -Xms128M -Xmx4G -jar server.jar
```

for Mac: `launch.command`:

```
#!/bin/sh
cd "$( dirname "$0" )"
java -Xms128M -Xmx4G -jar server.jar
```
> Additionally for Mac and Linux you might need to make the script executable. You can learn how to do that [here](https://askubuntu.com/questions/229589/how-to-make-a-file-e-g-a-sh-script-executable-so-it-can-be-run-from-a-termi).
To get things running, will need to tweak [some settings](#Important-Fixes) after installation in the Mohist and CubicChunks.

---
## Important Fixes

#### Mohist settings
to fix the frozen mobs set the following in in `/mohist-config/entity.yml`
in Mohist build #292+ the option is in `/mohist-config/mohist.yml`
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
Recommended tested and working versions of Mohist 1.12.2 are `#220` and newer. (BTE servers are currently using `#223`) 
>note: If your server is part of BungeeCord network, make sure you have Mohist version #193 or newer, otherwise, the vanilla clients won't be able to connect.
#### Cubicchunks versions
tested: #1184 and #1185 builds should work well. 
If you feel adventurous you can try newer versions (#1186+). The #1186 and newer introduced the shadow paging feature that doesn't work well right now and could likely freeze the server. To disable this, just set:
  ```B:useShadowPagingIO=false``` in `/config/cubicchunks.cfg`  

#### CubicWorldGen versions
tested: #145 works well. You can try newer versions and do some reports.

---
## Mods & Plugins Compatibility
#### Plugins Compatibility
<details><summary>Plugin List:</summary>

```
TODO
```

</details>

#### Mods Compatibility
<details><summary>Mod List:</summary>

```
TODO
```

</details>

## Vanilla and Bedrock guide

[Vanilla and Bedrock setup guide](https://gist.github.com/DaMatrix/ed9f4ae4b93f419da10ed81b6cbf9c52)


## Miscellaneous Info
* TODO 