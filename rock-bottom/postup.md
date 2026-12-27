# Rock Bottom, postup a odměny

## Upgrady

U Kováře (`/miningupgrades`) si za peníze kupuješ vylepšení, každé má víc úrovní a cena roste s každou další. Mimo jiné: rychlejší těžba, šance na dvojitou rudu, šance na rafinovanou rudu (prodá se dráž), víc kapacity/efektivity kyslíku, lepší prodejní cena, rychlejší obnova žil, rychlost pohybu, štěstí na lepší rudu, míň hladovění, pasivní úrok z peněz, kompaktnější ukládání rudy v inventáři, síla/odolnost v boji, rychlejší léčení a víc lootu z mobů.

## Rebirth

```
/miningrebirth
```
"Znovuzrození": začneš od nuly, ale za každý rebirth dostaneš **trvale vyšší cenu rudy při prodeji** a odměny. Příkaz se potvrzuje (`/miningrebirth potvrdit`) a funguje jen v Rock Bottom.

### Co k tomu potřebuješ

* odemčený **Netheritový krumpáč i meč** <img src="../obrazky/ikony/netherite_pickaxe.png" alt="" data-size="line"> <img src="../obrazky/ikony/netherite_sword.png" alt="" data-size="line"> (nemusí být zrovna v ruce),
* koupených alespoň **80 % úrovní upgradů** (73 z 91),
* u sebe **cenu rebirthu** (tabulka níž). Peníze ti stejně všechny zmizí, cena je jen podmínka.

### Co ztratíš

* všechny **upgrady**,
* všechny **peníze**,
* **krumpáč i meč** <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line"> <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> (vrátí se na dřevěné, úroveň 1).

### Co zůstane

Statistiky a žebříčky, **artefakty a úlomky**, **Schopnosti a Ultimáty**, gacha (pity, sbírka, historie), postup v bossech a advancementy. Nejlepší krumpáč <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line">, jaký jsi kdy měl, dál určuje počet slotů na artefakty.

### Co dostaneš

Každý rebirth přidá **+0,5×** k prodejní ceně rudy (Bankéř i Black Market), do 10. rebirthu. Násobí se s upgradem Prodejní bonus. Nad 10. rebirth už je to jen +0,1× za rebirth, spíš pro prestiž.

| Rebirth | Cena | Prodejní cena rudy | Odměna |
|---|---|---|---|
| 1. | 100 000 | ×1,5 | hudební disk **Chaos Reigns** <img src="../obrazky/ikony/nx_chaos_reigns_disc.png" alt="" data-size="line"> (v `/mail`, vyzvedneš v SMP), advancement *Reborn* (+500 peněz) |
| 2. | 150 000 | ×2 | |
| 3. | 225 000 | ×2,5 | advancement *Nimble Miner* → Schopnost **Rychlý úskok** <img src="../obrazky/ikony/sugar.png" alt="" data-size="line"> |
| 4. | 337 500 | ×3 | |
| 5. | 506 250 | ×3,5 | advancement *Master of the Depths* → sada úlomků 4★ |
| 6. | 759 375 | ×4 | |
| 7. | 1 139 063 | ×4,5 | |
| 8. | 1 708 594 | ×5 | |
| 9. | 2 562 891 | ×5,5 | |
| 10. | 3 844 336 | ×6 | advancement *Lord of the Crystal Core* |

Cena každého dalšího rebirthu je vždy **1,5×** vyšší než předchozí (100 000 × 1,5^počet dosavadních rebirthů). Počet rebirthů vidíš v `/mp`, v horní liště (bossbaru) a v žebříčku `/miningtop`.

Je to dlouhodobý cíl, ne jednorázový risk. Díky bonusu jsou další kola zpočátku rychlejší, později už ceny rostou rychleji než bonus.

## Artefakty

```
/artefakty
```
Artefakty jsou **pasivní schopnosti, které sbírají náboje**. Skládáš je ze **3 úlomků**: **Spouštěč** (kdy náboje přibudou), **Účinek** (co udělá jeden náboj) a **Pečeť** (jak se to upraví). Náboj se použije sám, když má efekt, a nevyprší. Úlomky padají z gachy a spojují se v Kovárně. Chybějící úlomek ti **Pašerák** (`/miningpasak`) vymění za 3 jiné. Vybavit můžeš až 5 artefaktů, sloty se odemykají lepším krumpáčem <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line"> a zůstávají i po rebirthu.

Všechny spouštěče, účinky, pečetě a čísla najdeš na samostatné stránce **[Artefakty](artefakty.md)**.

## Schopnosti a Ultimáty

```
/loadout
```
Bojový systém navrch nad mečem <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line">, **funguje jen proti mobům**, na těžbu nemá vliv.

* Pravý klik mečem <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> spustí **Schopnost** (kratší cooldown).
* Sneak + pravý klik spustí **Ultimát** (silnější, dlouhý cooldown).
* 2 sloty (jedna Schopnost a jeden Ultimát), permanentní, rebirth se jich netýká.

Přesná čísla všech Schopností a Ultimátů najdeš na stránce **[Schopnosti a Ultimáty](schopnosti.md)**.

## Gacha

```
/gacha
```
(nebo tlačítko Gacha v `/mp`)

Jediný způsob, jak získat **Ultimáty**. Stálý banner je pořád dostupný, eventové bannery propagují limitované Ultimáty, které jinde nedostaneš. Každý tah bez Ultimátu tě posouvá blíž ke garanci.

Celé vysvětlení — bannery, pity, 50/50 a garance — najdeš na samostatné stránce **[Gacha a bannery](gacha.md)**.

## Denní úkoly

```
/miningcontract
```
3 náhodné úkoly denně (těžba, prodej, zabíjení, hlubší výprava, Schopnosti, Ultimát, Kovárna), stejné pro všechny hráče, nové každý den v 6:00. Odměna vždy jen v penězích. Funguje jen v Rock Bottom.
