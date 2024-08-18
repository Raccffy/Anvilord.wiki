This page shows Anvilord's compression capabilities. At the moment of writing, version 1.0.0 was used.

## How the results were observed and sorted?

- Only world folder contents were used for benchmarking. Although additional data is omitted, world may include built-in resource pack, player data, etc.;
- Uncompressed size was compared;
- Result size difference was calculated using this formula: `100 - (100 / SOURCE_SIZE * COMPRESSED_SIZE)`.

Currently, only default settings results are avaliable.

### Multiple-byte units

- 1 KiB equals 1,024 bytes;
- 1 MiB equals 1,024 KiB;
- 1 GiB equals 1,024 MiB.

### Headers meaning

- **Best results.** World achieved higher than 10% compression rate;
- **Typical results.** World achieved 2 - 10% compression rate;
- **Worst results.** World achieved less than 2% compression rate.

## Best results

| World Name | Source size | Output size | Difference (in %) |
| --- | --- | --- | --- |
| [Radiant City v11.4](https://www.curseforge.com/minecraft/worlds/radiant-city) | 134.9 MiB | 83.5 MiB | 38.102 % |
| [Greenfield v0.4.6](https://greenfieldmc.net) | 571.5 MiB | 460.4 MiB | 19.44 % |
| [Greenfield v0.3.4](https://greenfieldmc.net) | 417.1 MiB | 352 MiB | 15.608 % |
| [The Reef #1](https://mcgs.crummy.com) | 55.2 MiB | 48.4 MiB | 12.319 % |
| [The Reef #2: Reef Harder](https://mcgs.crummy.com) | 393.9 MiB | 343.1 MiB | 12.897 % |
| [Pokemon Red v1.0](https://www.curseforge.com/minecraft/worlds/pokemon-red) | 67.7 MiB | 60.8 MiB | 10.192 % |

## Typical results

| World Name | Source size | Output size | Difference (in %) |
| --- | --- | --- | --- |
| [SB737's 5000 days in Hardcore Minecraft](https://www.planetminecraft.com/project/sb737-s-5000-days-in-hardcore-minecraft) | 1.2 GiB | 1.1 GiB | 8.333% |
| [Vertoak V12](https://www.curseforge.com/minecraft/worlds/vertoak-city) | 86 MiB | 79.5 MiB | 7.558 % |
| [Greenfield v0.1](https://greenfieldmc.net) | 133.4 MiB | 125.7 MiB | 5.772 % |
| [Greenfield v0.2](https://greenfieldmc.net) | 133.7 MiB | 126 MiB | 5.759 % |
| [The Reef #5: Winter Wonderreef](https://mcgs.crummy.com) | 5,153 KiB | 4,885 KiB | 5.2 % |
| [Functional Modern House](https://www.planetminecraft.com/project/functional-modern-house) | 49.3 MiB | 47.1 MiB | 4.462 % |
| [Japanese city on a custom island](https://www.planetminecraft.com/project/japanese-city-on-a-custom-island/) | 107.7 MiB | 104 MiB | 3.435 % |
| [Greenfield v0.5.4](https://greenfieldmc.net) | 1.64 GiB | 1.59 GiB | 3.049 % |
| [Abandoned City](https://www.planetminecraft.com/project/abandoned-city-5804681) | 111.4 MiB | 108.3 MiB | 2.783 % |
| [The Reef #4: The Timeline](https://mcgs.crummy.com) | 11.6 MiB | 11.3 MiB | 2.586 % |
| [Khiessal - medieval cliffside harbor city](https://www.planetminecraft.com/project/khiessal-medieval-cliffside-harbor-city) | 194 MiB | 188.9 MiB | 2.579 % |

## Worst results

| World Name | Source size | Output size | Difference (in %) |
| --- | --- | --- | --- |
| [The Reef #3: Skyblock Suburbs](https://mcgs.crummy.com) | 5,255 KiB | 5,227 KiB | 0.533 % |
| [City of Mondstadt](https://www.planetminecraft.com/project/city-of-mondstadt-from-genshin-impact-in-minecraft-1-1-scale/) | 80.7 MiB | 80.3 MiB | 0.496% |
| [Oneblock Original v3.0.2](https://www.curseforge.com/minecraft/worlds/oneblock) | 269.1 MiB | 268.2 MiB | 0.334 % |
| [Skyblock Classic Edition v.5.1.2](https://www.curseforge.com/minecraft/worlds/skyblock-classic-edition) | 35.6 MiB | 35.5 MiB | 0.309 % |
| [The Kingdom - An incredible Medieval Town (Jul 8, 2023)](https://www.curseforge.com/minecraft/worlds/the-kingdom-an-incredible-medieval-town) | 437.9 MiB | 437 MiB | 0.2 % |
| [OneBlock Reborn v1.1.5](https://www.curseforge.com/minecraft/worlds/oneblock-reborn) | 54.1 MiB | 54 MiB | 0.185 % |
| [LuckyMap 1.21.x](https://www.curseforge.com/minecraft/worlds/luckymap) | 13.7 MiB | 13.7 MiB | 0 % |