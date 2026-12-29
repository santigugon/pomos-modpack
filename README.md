# POMOS Minecraft — mods nuevos (fantasía medieval)

Complemento para el server de POMOS. Se instala **encima** del modpack
**[Better MC [FABRIC] BMC3 v45](https://www.curseforge.com/minecraft/modpacks/better-mc-fabric-bmc3/files/8051910)** (Minecraft 1.21.1, fabric 0.19.2).

> Este repo **no** trae mods ni archivos del modpack: trae la lista exacta y un instalador que
> baja cada mod de CurseForge (su servidor oficial) y revisa su huella SHA-1.

## Instalar (5 minutos)

1. Instala la **CurseForge App** → <https://www.curseforge.com/download/app>
2. Instala el modpack **Better MC [FABRIC] BMC3 v45** desde este link (tiene que ser **esa** versión): <https://www.curseforge.com/minecraft/modpacks/better-mc-fabric-bmc3/files/8051910>
3. Cierra Minecraft.
4. Baja el complemento: **[Releases → la más nueva → `pomos-complemento-….zip`](../../releases/latest)**
   (o *Code → Download ZIP* y usa la carpeta `complemento/`).
5. Descomprime y:
   - **Windows:** doble clic en `INSTALAR-Windows.bat`
     (si sale "Windows protegió tu PC": *Más información → Ejecutar de todas formas*).
   - **Mac:** clic derecho en `instalar-mac.command` → *Abrir* → *Abrir*.
6. Un mod (Mo' Creatures Port) no permite descargas automáticas: se abre su página de CurseForge,
   dale **Download** y el instalador lo toma solito de tu carpeta *Descargas*.
7. Abre CurseForge → tu perfil de Better MC → **Play**. La dirección del server te la da
   `/pomos-mods` en el Discord de POMOS.

**Quitarlo:** `DESINSTALAR-Windows.bat` (Windows) o `bash instalar-mac.command --desinstalar` (Mac).
Lo que el instalador reemplaza se guarda en `mods-respaldo-POMOS-<fecha>` dentro de tu perfil y se regresa al desinstalar.

**No le des "Update" al modpack en CurseForge.** Cuando el server cambie, aquí sale un complemento nuevo.

## Qué instala (versión `r-b3478377b826`)

| Mod | Versión | Archivo | De dónde |
|---|---|---|---|
| AzureLib | 3.2.14 | `azurelib-fabric-1.21.1-3.2.14.jar` | [CDN oficial](https://edge.forgecdn.net/files/10495/205/azurelib-fabric-1.21.1-3.2.14.jar) |
| Better Combat [Fabric & Forge] | 2.4.0 | `bettercombat-fabric-2.4.0+1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/8430/243/bettercombat-fabric-2.4.0%2B1.21.1.jar) |
| ChocoCraft | 0.11.12 | `chococraft-1.21.1-fabric-0.11.12.jar` | [CDN oficial](https://edge.forgecdn.net/files/7697/768/chococraft-1.21.1-fabric-0.11.12.jar) |
| CorgiLib | 5.0.0.10 | `Corgilib-Fabric-1.21.1-5.0.0.10.jar` | [CDN oficial](https://edge.forgecdn.net/files/9113/610/Corgilib-Fabric-1.21.1-5.0.0.10.jar) |
| Creeper Overhaul | 4.0.6 | `CreeperOverhaul-fabric-1.21.1-4.0.6.jar` | [CDN oficial](https://edge.forgecdn.net/files/6051/282/CreeperOverhaul-fabric-1.21.1-4.0.6.jar) |
| Critters and Companions | 2.4.1 | `crittersandcompanions-fabric-1.21.1-2.4.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/8339/179/crittersandcompanions-fabric-1.21.1-2.4.1.jar) |
| Data Anchor | 2.0.0.18 | `Data_Anchor-fabric-1.21.1-2.0.0.18.jar` | [CDN oficial](https://edge.forgecdn.net/files/9372/691/Data_Anchor-fabric-1.21.1-2.0.0.18.jar) |
| Eldritch Mobs | 1.16.4 | `eldritch-mobs-1.16.4.jar` | [CDN oficial](https://edge.forgecdn.net/files/6148/337/eldritch-mobs-1.16.4.jar) |
| Ender Zoology | 21.1.4 | `EnderZoology-v21.1.4-1.21.1-Fabric.jar` | [CDN oficial](https://edge.forgecdn.net/files/7021/584/EnderZoology-v21.1.4-1.21.1-Fabric.jar) |
| Enhanced Celestials - Blood, Blue, & Harvest (Super) Moons | 6.0.2.6 | `Enhanced-Celestials-Fabric-1.21.1-6.0.2.6.jar` | [CDN oficial](https://edge.forgecdn.net/files/8592/328/Enhanced-Celestials-Fabric-1.21.1-6.0.2.6.jar) |
| Fabric API | 0.116.19 | `fabric-api-0.116.19-1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/10034/317/fabric-api-0.116.19-1.21.1.jar) — reemplaza `fabric-api-0.116.11+1.21.1.jar` |
| Flingshot - More Than Just a Slingshot | 1.0.2 | `flingshot-1.0.2+fabric-1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/8281/18/flingshot-1.0.2%2Bfabric-1.21.1.jar) |
| GeckoLib | 4.9.6 | `geckolib-fabric-1.21.1-4.9.6.jar` | [CDN oficial](https://edge.forgecdn.net/files/9938/989/geckolib-fabric-1.21.1-4.9.6.jar) — reemplaza `geckolib-fabric-1.21.1-4.8.4.jar` |
| The Graveyard (Fabric/Neoforge) | 4.0.1 | `graveyard-FABRIC-4.0.1+mc1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/9346/776/graveyard-FABRIC-4.0.1%2Bmc1.21.1.jar) |
| Guard Villagers (Fabric/Quilt) | 2.1.2 | `guardvillagers-2.1.2-1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/7813/946/guardvillagers-2.1.2-1.21.1.jar) |
| Immersive Armors | 1.7.7 | `immersive_armors-1.7.7-1.21.1-fabric.jar` | [CDN oficial](https://edge.forgecdn.net/files/9857/604/immersive_armors-1.7.7-1.21.1-fabric.jar) |
| MCA Reborn [Fabric/Forge] | 7.8.6 | `mca-fabric-7.8.6-1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/10609/12/mca-fabric-7.8.6-1.21.1.jar) |
| Mobs of Mythology | 3.1.0 | `mobs_of_mythology-fabric-1.21.1-3.1.0.jar` | [CDN oficial](https://edge.forgecdn.net/files/9622/54/mobs_of_mythology-fabric-1.21.1-3.1.0.jar) |
| Mo' Creatures Port | 1.6 (mod 12.0.5) | `mocreatures-1.6-fabric-1.21.1.jar` | [página CurseForge](https://www.curseforge.com/minecraft/mc-mods/mo-creatures-backport/files/9940853) (descarga manual) |
| Mutant Monsters | 21.1.1 | `MutantMonsters-v21.1.1-1.21.1-Fabric.jar` | [CDN oficial](https://edge.forgecdn.net/files/7232/508/MutantMonsters-v21.1.1-1.21.1-Fabric.jar) |
| playerAnimator | 2.0.4 | `player-animation-lib-fabric-2.0.4+1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/7389/821/player-animation-lib-fabric-2.0.4%2B1.21.1.jar) |
| MrCrayfish's Furniture Mod: Refurbished | 1.0.22 | `refurbished_furniture-fabric-1.21.1-1.0.22.jar` | [CDN oficial](https://edge.forgecdn.net/files/7473/562/refurbished_furniture-fabric-1.21.1-1.0.22.jar) |
| Simply Swords [Fabric & Forge] | 1.63.0 | `simplyswords-fabric-1.63.0-1.21.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/7704/401/simplyswords-fabric-1.63.0-1.21.1.jar) |
| Simply Tooltips | 0.1.3 | `SimplyTooltips-fabric-0.1.3.jar` | [CDN oficial](https://edge.forgecdn.net/files/7718/625/SimplyTooltips-fabric-0.1.3.jar) |
| SmartBrainLib (Forge/Fabric/Quilt) | 1.16.11 | `SmartBrainLib-fabric-1.21.1-1.16.11.jar` | [CDN oficial](https://edge.forgecdn.net/files/7055/146/SmartBrainLib-fabric-1.21.1-1.16.11.jar) |
| The Twilight Forest | 4.8.796 | `twilightforest-fabric-1.21.1-4.8.796.jar` | [CDN oficial](https://edge.forgecdn.net/files/9348/759/twilightforest-fabric-1.21.1-4.8.796.jar) |
| VillagersTradingPlus | 1.1.1 | `villagertradingplus-fabric-mc1.21.1-1.1.1.jar` | [CDN oficial](https://edge.forgecdn.net/files/9346/743/villagertradingplus-fabric-mc1.21.1-1.1.1.jar) |

¿Prefieres hacerlo a mano? En CurseForge: tu perfil → *Add Content* → busca cada mod de la tabla y escoge
**exactamente** ese archivo. Borra de `mods/` los archivos que dice "reemplaza".

---
*English:* add-on for the POMOS server. Install the Better MC modpack version above from CurseForge, then run the
installer from the latest release. It downloads every mod from CurseForge's official CDN and checks its SHA-1;
no third-party files are redistributed here.
