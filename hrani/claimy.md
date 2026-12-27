# Claimy, ochrana pozemku

Claimy chrání tvoji stavbu před cizími hráči. Nikdo ti bez dovolení nerozbije bloky, neotevře truhly <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> ani nic jiného. Funguje po **chunkách** (16×16 bloků).

## Založení a rozšíření

```
/claim
```
Založí nový claim na chunku, kde stojíš. Jestli stojíš hned vedle **svého vlastního** claimu, místo nového claimu se ten stávající **rozšíří** o další chunk.

```
/claim create <název>
```
To samé, ale rovnou dáš claimu jméno (funguje stejně chytře, vedle vlastního claimu rozšíří místo založení nového).

Když založíš **nový** claim, dostaneš k němu automaticky i **domov se stejným jménem** na místě, kde stojíš (u `/claim` bez jména dostane stejné automatické jméno jako claim). Počítá se do limitu domovů: když ho máš plný, domov se nepřidá. Domov se stejným jménem, který už máš, se nepřepíše. Rozšíření claimu o chunk domov nepřidává.

```
/claim addchunk
```
Přidá chunk, na kterém stojíš, k sousednímu vlastnímu claimu (musíš stát hned vedle něj).

```
/claim delchunk
```
Odebere chunk, na kterém stojíš, z claimu (claim musí mít aspoň 2 chunky).

```
/claim unclaim
```
Smaže celý claim, ve kterém stojíš. Nejde to vrátit, proto musíš pro potvrzení přesně opsat název claimu (i velká a malá písmena).

## Kolik claimů/chunků můžu mít?

Záleží na tvojí aktivitě na Discordu, viz [Odměny za aktivitu](../zaciname/odmeny-za-aktivitu.md). Počet chunků je **celkový součet přes všechny tvoje claimy dohromady**, takže si můžeš rozdělit "rozpočet" mezi víc menších území, nebo mít jedno velké.

Claimy i chunky navíc si můžeš **dokoupit** v `/profil` > Vylepšení (viz [Za co utrácet](../ekonomika/za-co-utracet.md)).

## Správa claimu

| Příkaz | Co dělá |
|---|---|
| `/claim rename <nový_název>` | Přejmenuje claim (bez mezer, max. 32 znaků) |
| `/claim list` | Seznam tvých claimů |
| `/claim tp <název>` | Teleport do claimu (tvého nebo kam tě pozvali), jen VIP |
| `/claim setspawn` | Nastaví přesný bod, kam tě `/claim tp` doteleportuje, jen VIP |
| `/claim transfer <hráč>` | Převede claim na jiného hráče (musí být online, po převodu už do claimu přístup nemáš). Pro potvrzení musíš přesně opsat název claimu. |
| `/claim see` | Vizuálně ti ukáže hranice claimu (jen ty to vidíš) |

## Kamarádi a přístup

```
/claim trust <hráč>
/claim untrust <hráč>
```
Přidá/odebere hráče do "trusted" skupiny. Trusted hráči mají v tvém claimu víc práv než cizí (podle nastavení flagů). Trusted hráčů může být v jednom claimu kolik chceš.

Kdo je v claimu trusted, uvidíš v `/claim list` → klik na claim (řádek **Trusted hráči**).

```
/claim settings
```
Otevře menu s podrobným nastavením, co smí dělat **trusted** hráči a co **ostatní**: stavět, bourat, otevírat truhly <img src="../obrazky/ikony/chest.png" alt="" data-size="line">/dveře <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, sbírat/vyhazovat itemy, útočit na entity, a taky claim-wide nastavení jako PvP, exploze, mobové, šíření ohně a sníh v zimě.

Pod „stavět" spadá i **vylití kbelíku** <img src="../obrazky/ikony/bucket.png" alt="" data-size="line"> (voda <img src="../obrazky/ikony/water_bucket.png" alt="" data-size="line">, láva <img src="../obrazky/ikony/lava_bucket.png" alt="" data-size="line">, prášek sněhu <img src="../obrazky/ikony/powder_snow_bucket.png" alt="" data-size="line">), **položení loďky, vozíku, stojanu, obrazu nebo rámečku** <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> <img src="../obrazky/ikony/minecart.png" alt="" data-size="line"> <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line"> <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> a pod „bourat" **nabrání kbelíkem** a **rozšlapání pole nebo želvích vajíček** <img src="../obrazky/ikony/turtle_egg.png" alt="" data-size="line">. Nikdo cizí ti tak do claimu nepustí vodu ani nevypustí jezírko.

Útok na moby má tři nastavení:
- **„Útok na hostilní moby“:** zombie, creepeři, slizy, phantomové, a z divokých zvířat medvědi a krokodýli
- **„Útok na zvířata“:** krávy, prasata, vesničané a ostatní nehostilní moby
- **„Útok na mazlíčky“:** ochočení psi, kočky, papoušci, koně a ochočená divoká zvířata

Můžeš tak třeba ostatním dovolit čistit claim od hostilních mobů a lovit krávy, ale zakázat jim sáhnout na tvého psa. Platí to i pro šípy <img src="../obrazky/ikony/arrow.png" alt="" data-size="line">, trojzubce <img src="../obrazky/ikony/trident.png" alt="" data-size="line">, rybářský prut <img src="../obrazky/ikony/fishing_rod.png" alt="" data-size="line"> a škodlivé lektvary <img src="../obrazky/ikony/potion.png" alt="" data-size="line"> (otrava, slabost, poškození). Léčivé lektvary použít jde.

Pod „interakce s entitami" spadá rozbíjení a používání rámečků <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line">, obrazů <img src="../obrazky/ikony/painting.png" alt="" data-size="line">, stojanů na brnění <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line">, loděk <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> a vozíků <img src="../obrazky/ikony/minecart.png" alt="" data-size="line">, obchod s vesničany, vodítko <img src="../obrazky/ikony/lead.png" alt="" data-size="line">, jízda na cizím zvířeti, krmení a podobně.

Pod „interakce s bloky" spadá všechno, na co jde kliknout: truhly <img src="../obrazky/ikony/chest.png" alt="" data-size="line">, tlačítka <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, páky <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, zvony <img src="../obrazky/ikony/bell.png" alt="" data-size="line">, ponk <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">, kovadlina <img src="../obrazky/ikony/anvil.png" alt="" data-size="line">, postele <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line"> a podobně. Rozhoduje, kde truhla stojí, ne kde stojíš ty. Dveře <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, poklopy <img src="../obrazky/ikony/oak_trapdoor.png" alt="" data-size="line"> a branky <img src="../obrazky/ikony/oak_fence_gate.png" alt="" data-size="line"> mají vlastní nastavení.

**Ochrana zvenku platí vždycky:** do claimu nejde zvenku natlačit ani vytáhnout bloky pístem <img src="../obrazky/ikony/piston.png" alt="" data-size="line">, natéct vodou nebo lávou, ani nic vystřelit nebo vylít dispenserem <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">. Hostilní mobové (enderman, zombie u dveří <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, wither) v claimu neničí bloky.

## Fly v claimu

```
/claim fly
```
Zapne/vypne létání, **jen pro VIP**. Funguje jen uvnitř claimu, kde máš přístup (vlastní nebo trusted). Opustíš-li claim, létání se samo vypne.
