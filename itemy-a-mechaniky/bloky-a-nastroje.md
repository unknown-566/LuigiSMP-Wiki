# Bloky a nástroje

## Autoplacer
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="nápad" data-size="line"> *Komunitní nápad.*

Položený vypadá jako obyčejný dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line"> (v inventáři ho poznáš podle dřevěného bloku v „puse"), ale místo vystřelování **pokládá bloky**, šikovné na automatizované stavby.

* **Každý redstone signál = 1 blok** <img src="../obrazky/ikony/redstone.png" alt="" data-size="line"> před otvor (páka <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, tlačítko <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, redstone hodiny, observer <img src="../obrazky/ikony/observer.png" alt="" data-size="line">…). Míří tam, kam míří otvor, i nahoru nebo dolů.
* Bloky do něj dáš **pravým klikem** jako do dispenseru <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">, nebo ho **napojíš na hopper** <img src="../obrazky/ikony/hopper.png" alt="" data-size="line">. Komparátor <img src="../obrazky/ikony/comparator.png" alt="" data-size="line"> ukazuje, jak je plný.
* Pokládá jen **bloky**. Když v něm žádný není (nebo je před ním překážka), jen cvakne. Neumí bloky, které by přišly o obsah nebo jsou dvoublokové (shulker boxy <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line">, bannery <img src="../obrazky/ikony/white_banner.png" alt="" data-size="line">, hlavy <img src="../obrazky/ikony/skeleton_skull.png" alt="" data-size="line">, postele <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line">, dveře <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, vysoké květiny). Umí i custom bloky ze serveru.
* Bloky se směrem (kmeny <img src="../obrazky/ikony/oak_log.png" alt="" data-size="line">, schody <img src="../obrazky/ikony/oak_stairs.png" alt="" data-size="line">, pozorovatele <img src="../obrazky/ikony/observer.png" alt="" data-size="line">, písty <img src="../obrazky/ikony/piston.png" alt="" data-size="line">…) natočí stejně jako autoplacer.
* Položí jen to, co by na tom místě vydrželo: pochodeň <img src="../obrazky/ikony/torch.png" alt="" data-size="line">, květinu <img src="../obrazky/ikony/poppy.png" alt="" data-size="line"> nebo kaktus <img src="../obrazky/ikony/cactus.png" alt="" data-size="line"> do vzduchu nedá a vezme jiný slot. Do vody pokládá schody <img src="../obrazky/ikony/oak_stairs.png" alt="" data-size="line">, ploty <img src="../obrazky/ikony/oak_fence.png" alt="" data-size="line">, lucerny <img src="../obrazky/ikony/lantern.png" alt="" data-size="line">… zatopené, jako když je položíš rukou.
* Umí položit i další **autoplacer** <img src="../obrazky/ikony/nx_autoplacer.png" alt="" data-size="line"> a ten pak funguje normálně.
* **Shift + pravý klik prázdnou rukou** otevře menu, kde vybereš, ze kterého slotu bere (aktuální režim ukáže i lišta nad hotbarem, když autoplacer otevřeš):

| Režim | Co dělá |
|---|---|
| **Náhodně** (výchozí) | náhodný slot s blokem, jako normální dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line"> |
| **Postupně** | slot 1, 2, 3… dokola: dá se tak skládat vzor ze dvou druhů bloků |
| **První slot** | vždy první blok zleva |

* Nepoloží blok do **cizího claimu** ani do chráněného spawnu zvenku a v Rock Bottomu nefunguje.
* Rozbiješ-li ho, **obsah vypadne na zem** a autoplacer <img src="../obrazky/ikony/nx_autoplacer.png" alt="" data-size="line"> dostaneš zpátky.
* Výbuch (creeper, TNT <img src="../obrazky/ikony/tnt.png" alt="" data-size="line">) ho zničí stejně jako dispenser <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">: obsah vypadne celý, ale samotný autoplacer vypadne jen s běžnou šancí jako ostatní bloky (u creepera zhruba každý třetí). Pozor, když s ním pokládáš TNT.

## Vylepšené truhly
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="nápad" data-size="line"> *Komunitní nápad.*

Truhly <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> s mnohem větší kapacitou. Obsah je rozdělený na **stránky po 45 místech**, mezi kterými listuješ šipkami dole v okně.

| Truhla | Místa | Stránky |
|---|---|---|
| Měděná <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> | 45 | 1 |
| Železná <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> | 90 | 2 |
| Zlatá <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> | 135 | 3 |
| Diamantová <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> | 180 | 4 |
| Obsidiánová <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line"> | 225 | 5, navíc **přežije výbuch** |

**Jak ji získáš:** polož obyčejnou truhlu <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> a klikni na ni pravým tlačítkem s **upgrade modulem** <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line">. Věci, co v ní už byly, zůstanou uvnitř. Vylepšuje se vždy o jednu úroveň (Měď <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> → Železo <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> → Zlato <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> → Diamant <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> → Obsidián <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line">). Dvojitou truhlu vylepšit nejde, nejdřív ji rozděl.

| | |
|---|---|
| **Měď**<br>![Měď](../obrazky/recepty/chest_upgrade_copper.png) | **Železo**<br>![Železo](../obrazky/recepty/chest_upgrade_iron.png) |
| **Zlato**<br>![Zlato](../obrazky/recepty/chest_upgrade_gold.png) | **Diamant**<br>![Diamant](../obrazky/recepty/chest_upgrade_diamond.png) |
| **Obsidián**<br>![Obsidián](../obrazky/recepty/chest_upgrade_obsidian.png) |  |

Do každého modulu patří **[Magic Core](emeraldova-vybava.md#magic-core)** <img src="../obrazky/ikony/nx_magic_core.png" alt="" data-size="line">. Do Obsidiánového navíc potřebuješ **Netherite Nugget** <img src="../obrazky/ikony/nx_netherite_nugget.png" alt="" data-size="line">. Vyrobíš ho z Netherite Ingotu <img src="../obrazky/ikony/netherite_ingot.png" alt="" data-size="line"> a zpátky ho z nuggetů složíš:

| | |
|---|---|
| **Netherite Nugget**<br>![Netherite Nugget recept](../obrazky/recepty/netherite_nugget.png) | **Netherite Ingot**<br>![Netherite Ingot z nuggetů](../obrazky/recepty/netherite_ingot.png) |

* Otevřít ji může víc lidí najednou, všichni vidí stejný obsah.
* Když ji rozbiješ, **obsah vypadne na zem** a truhlu <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> dostaneš zpátky se stejnou úrovní.
* **Hoppery s ní nefungují** <img src="../obrazky/ikony/hopper.png" alt="" data-size="line"> (nic do ní ani z ní nepřesunou) a komparátor <img src="../obrazky/ikony/comparator.png" alt="" data-size="line"> u ní ukazuje 0. Na automatizaci použij obyčejné truhly <img src="../obrazky/ikony/chest.png" alt="" data-size="line">.
* Nespojí se s truhlou <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> vedle do dvojité.
* V cizím claimu ji otevřeš jen s právem na kontejnery.

## Mušketa Brown Bess
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="nápad" data-size="line"> *Komunitní nápad.*

Historická palná zbraň, nabíjí se ve dvou krocích (nejdřív Prachový pytlík <img src="../obrazky/ikony/nx_powder_pouch.png" alt="" data-size="line">, pak Kulička <img src="../obrazky/ikony/nx_musket_ball.png" alt="" data-size="line">), pak vystřelíš pravým klikem. Slušné poškození, ale dlouhý cooldown mezi výstřely a omezená výdrž.

Na mušketu potřebuješ i **[Magic Core](emeraldova-vybava.md#magic-core)** <img src="../obrazky/ikony/nx_magic_core.png" alt="" data-size="line">.

**Recepty (crafting table):** <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">

| | |
|---|---|
| **Mušketa**<br>![Mušketa](../obrazky/recepty/musket.png) | **Prachový pytlík**<br>![Prachový pytlík](../obrazky/recepty/powder_pouch.png) |
| **Kulička do muškety**<br>![Kulička do muškety](../obrazky/recepty/musket_ball.png) |  |


## Vrhací cihla
<img src="../obrazky/ikony/redstone_lamp_on.png" alt="nápad" data-size="line"> *Komunitní nápad.*

Házecí předmět (na bázi sněhové koule <img src="../obrazky/ikony/snowball.png" alt="" data-size="line">), zasáhne poškozením a šancí na zpomalení, a má malou šanci rozbít poblíž skleněnou tabuli <img src="../obrazky/ikony/glass_pane.png" alt="" data-size="line">.

![Vrhací cihla recept](../obrazky/recepty/throwing_brick.png)
