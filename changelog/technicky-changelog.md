# Technický changelog

Drobné změny serveru po jednotlivých buildech. Velké novinky se oznamují na Discordu, tady je seznam všeho menšího, co se změnilo.

**Verze** `2.8.XXXX`: `2.8` je hlavní verze serveru, `XXXX` číslo buildu (každý zápis sem = +1). Buildy do 2.8.0004b byly beta (`b` na konci), od 2.8.0005 je verze vydaná. Od updatu 2.9b je hlavní verze `2.9b`, buildy se číslují od `2.9b.0001`.

---

## 2.9b.0001 · 29. 12. 2026

### Nové
* **Zimní sníh:** v zimě zůstává ležet a pomalu se vrství, po zimě sám odtaje. V claimech se nevrství, dokud to majitel nezapne v `/claim settings` položkou Sníh v zimě.
* **Batohy:** v popisku batohu vidíš, co v něm je a kolik toho je.
* **Draci:** od jednoho druhu můžeš mít až 5 draků. Jejich jména a hvězdy vidíš v `/mcpets`.
* **Draci, obrana:** když na dospělého draka někdo zaútočí, ubrání se. Pomáhá ti i v boji s moby a hlídá tě, i když jsi AFK.
* **Draci, chování:** venku se rozhlížejí, toulají se kolem tebe, žebrají o jídlo a zdraví se s ostatními draky.
* **Chat na serveru** se počítá do levelu na Discordu, když máš propojený účet.
* **`/profil`:** hlava ukazuje aktuální období a kdy skončí. V pauze (Esc) je tlačítko **Profil** s rychlou nabídkou.
* **`/wiki`:** odkaz na tuhle wiki ve tvém jazyce.
* **VIP:** každý pracovní stůl má vlastní příkaz, třeba `/crafting` nebo `/enderchest`.
* **Seznam serverů a tab** mají nový vzhled.

### Změny
* **Dračí zbroj** je silná jako netheritová: má odolnost proti odhození, dobře se enchantuje a neshoří.
* **Dračí kompas** praskne, jakmile dojdeš do jeskyně jeho druhu, ve které leží vejce.
* **Dračí kouzla** míří na cíl a jejich síla je mezi druhy vyrovnaná. Water a Night útočí mnohem rychleji.
* **Dračí XP:** drak je dostane i za moba, kterého trefil on a dorazíš ho ty.
* **`/rtp`** hledá místo několikrát rychleji.
* **Pošta:** tlačítko Vyzvednout vše je nahoře v seznamu.
* **Jukebox Collection** <img src="../obrazky/ikony/jukebox.png" alt="" data-size="line"> počítá i disk Blossoming <img src="../obrazky/ikony/nx_blossoming_disc.png" alt="" data-size="line">.
* **Nameplate Starry Sky:** disk Trick or Treat <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line"> už k němu nepotřebuješ, protože se dal získat jen na Halloweenu.

### Opravy
* **`/rtp`** tě občas dalo do jeskyně.
* **Draci** se dusili v blocích a ve vzduchu občas měli animaci chůze.
* **Odpojení na drakovi:** po návratu jsi mohl spadnout, teď tě drak zase posadí do sedla.
* **Provázek** <img src="../obrazky/ikony/string.png" alt="" data-size="line"> byl neviditelný a nástražné pasti nespínaly.
* **Dračí kompasy** se neukazovaly v knize receptů.

Viz [Draci](../custom-mobove/draci.md), [Dračí zbroj](../custom-mobove/draci-zbroj.md), [Roční období](../itemy-a-mechaniky/rocni-obdobi.md), [Claimy](../hrani/claimy.md), [Batohy](../itemy-a-mechaniky/batohy.md), [Profil](../hrani/profil.md), [Odměny za aktivitu](../zaciname/odmeny-za-aktivitu.md) a [VIP](../vip/vyhody.md).

---

## 2.9b · 27. 12. 2026

### Nové
* **Draci:** v overworldu je ukrytých osm druhů dračích jeskyní a v každé leží vejce. Draka si vychováš zlatými jablky <img src="../obrazky/ikony/golden_apple.png" alt="" data-size="line">, létáš na něm, má vlastní kouzlo a vylepšíš ho až na pět hvězd. K jeskyním vedou kompasy, pro každý druh jeden.
* **Dračí zbroj:** osm sad ze šupin, které drak shodí s každou novou hvězdou. Celá sada na sobě má sílu podle druhu draka.
* **Disk Blossoming** <img src="../obrazky/ikony/nx_blossoming_disc.png" alt="" data-size="line">: vyrobíš ho z libovolného vanilla disku <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line"> a jedné šupiny od každého z osmi draků. Hudba: [MongooseOST](https://www.youtube.com/watch?v=zx6aolRAumo).
* **Roční období:** jaro, léto, podzim a zima po 21 dnech. Mění barvu trávy a listí, růst plodin, výkupní ceny i počasí. Aktuální období ukáže `/season`, růst plodin `/season crops`.
* **Kosa:** sklidí a znovu osadí pole od 3x3 do 7x7 a pravým klikem se roztočí kolem tebe. Vyrobíš ji v sedmi materiálech.
* **Kladivo:** těží 3x3, taky v sedmi materiálech.
* **Enchanty na kosu a kladivo:** Swath, Swift, Honed, Momentum, Delve a Searing. Padají v enchantovacím stole <img src="../obrazky/ikony/enchanting_table.png" alt="" data-size="line"> a prodávají je knihovníci.
* **Batohy:** tři velikosti na 27, 36 a 54 míst.
* **Item Speedrun (`/isr`):** kolo ti vylosuje item a ty ho v novém světě sháníš na čas, sám nebo proti jinému hráči. Za výhru v souboji je $250.
* **Kosmetika:** v `/profil` > Kosmetika přibylo 6 aur, 5 stop šípů <img src="../obrazky/ikony/arrow.png" alt="" data-size="line"> a 6 efektů zabití.
* **Pošta, Vyzvednout vše:** tlačítko v poště nebo `/mail claimall` vyzvedne naráz všechny odměny pro svět, kde právě jsi.
* **Přeskočení noci:** když jde někdo spát, noc se po 15 sekundách přeskočí. Kdo je proti, zmáčkne v chatu [Nepřeskakovat] nebo napíše `/noc`.
* **Úkoly pro začátek (`/checklist`):** pět úkolů pro hráče, kteří mají odehráno méně než 10 hodin, dohromady za $1 600.
* **Advancementy:** nové za kosu, kladivo, batohy, dračí kompasy, draky a dračí zbroj.

### Změny
* **Resource pack:** barvy ročních období jsou druhý povinný resource pack, stáhne se sám.
* **VIP:** neomezené rerolly v Item Speedrunu, ostatní mají 5 na běh.

Viz [Draci](../custom-mobove/draci.md), [Dračí zbroj](../custom-mobove/draci-zbroj.md), [Roční období](../itemy-a-mechaniky/rocni-obdobi.md), [Kosa a kladivo](../itemy-a-mechaniky/kosa-a-kladivo.md), [Batohy](../itemy-a-mechaniky/batohy.md), [Item Speedrun](../zabava/item-speedrun.md), [Přeskočení noci](../hrani/preskoceni-noci.md), [Pošta](../hrani/posta.md), [Jak vydělat](../ekonomika/jak-vydelat.md) a [Za co utrácet](../ekonomika/za-co-utracet.md).

---

## 2.8.0017 · 27. 12. 2026

### Nové
* **Kuchyně:** vaření v hrnci, krájecí prkénko, rajčata, zelí, cibule a spousta nových jídel a pití. Nápoje jdou i položit na blok.
* **Adventní kalendář (`/advent`):** na každý prosincový den jedna odměna.
* **Pošta, archiv:** přečtené zprávy si uklidíš čtverečkem vpravo vedle zprávy.
* **Claimy:** s novým claimem dostaneš rovnou i domov, který se jmenuje stejně, pokud máš volné místo.
* **Domovy:** nové ikony Pizza <img src="../obrazky/ikony/nx_pizza.png" alt="" data-size="line"> a Liška.
* **Nastavení, Double Jump:** VIP si ho zapnou a vypnou i v `/nastaveni`.

### Změny
* **Soukromé zprávy (`/msg`, `/tell`, `/w`):** mají nový vzhled. Klikneš na jméno a rovnou odepisuješ. Když je hráč AFK, dozvíš se to.
* **Discord:** u odpovědi z Discordu je v chatu vidět, na jakou zprávu odpovídá.
* **Pojištění:** když tě zachrání, napíše ti souřadnice a nabídne `/back`.
* **Malá jídla** se jí dvakrát rychleji.
* **Advancementy:** mají anglické názvy a popisy.
* **Autoplacer:** umí položit další autoplacer.
* **TNT, koberce a koleje** <img src="../obrazky/ikony/tnt.png" alt="" data-size="line"> jdou duplikovat písty <img src="../obrazky/ikony/piston.png" alt="" data-size="line">.

### Opravy
* **Autoplacer:** pokládal pochodně <img src="../obrazky/ikony/torch.png" alt="" data-size="line">, květiny a kaktusy <img src="../obrazky/ikony/cactus.png" alt="" data-size="line"> i tam, kde nemůžou stát.
* **Teleporty:** šlo spustit několik odpočtů naráz a spamovat `/tpa`. Po každém přijetí `/tpa` navíc přišla hláška, že byl teleport zrušen.
* **Claimy:** rozšíření přes `/claim` počítalo limit chunků jen z jednoho claimu, teď ze všech dohromady.
* **Double Jump:** rušil zranění z každého pádu, teď jen po skoku. Skáčeš taky tam, kam se díváš.
* **AFK:** hláška chodila někdy dvakrát.
* **Nastavení, Můj nameplate:** tlačítko nic nedělalo.
* **Spawn:** pole šlo rozšlapat skokem.

Viz [Kuchyně](../itemy-a-mechaniky/kuchyne.md), [Pošta](../hrani/posta.md), [Claimy](../hrani/claimy.md), [Nastavení](../zaciname/nastaveni.md), [Adventní kalendář](../zabava/advent.md) a [Nameplaty](../zabava/nameplaty.md).

---

## 2.8.0016 · 29. 10. 2026

### Změny
* **Výkup bere asi 500 dalších věcí:** květiny <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, listí, tráva, mech, popínavky, korály, ametystové krystaly, sculk, nether rostliny a bloky, rudy vytěžené se Silk Touch (cena podle toho, co z nich padá), kbelíky s vodou <img src="../obrazky/ikony/bucket.png" alt="" data-size="line">, lávou, mlékem a rybami, hlavy <img src="../obrazky/ikony/skeleton_skull.png" alt="" data-size="line">, elytra <img src="../obrazky/ikony/elytra.png" alt="" data-size="line">, music disky <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line">, pottery sherdy, trim templaty, chainmail <img src="../obrazky/ikony/chainmail_chestplate.png" alt="" data-size="line"> a koňská brnění.
* **Výkup, barevné věci:** díky cenám květin a barviv se vykupuje i barevná vlna <img src="../obrazky/ikony/white_wool.png" alt="" data-size="line">, sklo <img src="../obrazky/ikony/glass.png" alt="" data-size="line">, terakota <img src="../obrazky/ikony/terracotta.png" alt="" data-size="line">, beton <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line">, postele <img src="../obrazky/ikony/red_bed.png" alt="" data-size="line">, svíčky <img src="../obrazky/ikony/candle.png" alt="" data-size="line"> a shulkery <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line"> ve všech barvách.
* **Výkup, měď a beton:** zoxidovaná a voskovaná měď stojí stejně jako obyčejná, beton <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line"> stejně jako betonový prášek.
* **Výkup, dort:** <img src="../obrazky/ikony/cake.png" alt="" data-size="line"> pevně za $3.

### Opravy
* **Výkup, oloupané dřevo:** oloupané kmeny a dřevo výkupčí vůbec nebral, i když cenu mít měly.

Viz [Jak vydělat](../ekonomika/jak-vydelat.md).

---

## 2.8.0015 · 29. 10. 2026

### Nové
* **Objednávky (`/order`):** obchod mezi hráči. Vytvoříš objednávku na item s cenou za kus, peníze se strhnou hned a ostatní ti věci doručí. Vyprší po 7 dnech.
* **Claimy, útok na moby po skupinách:** zvlášť „Útok na hostilní moby“, „Útok na zvířata“ a nový „Útok na mazlíčky“ (ochočení psi, kočky, papoušci, koně a ochočená divoká zvířata). Divocí medvědi a krokodýli se počítají jako hostilní. Platí i pro šípy <img src="../obrazky/ikony/arrow.png" alt="" data-size="line">, trojzubce <img src="../obrazky/ikony/trident.png" alt="" data-size="line">, rybářský prut <img src="../obrazky/ikony/fishing_rod.png" alt="" data-size="line"> a škodlivé lektvary <img src="../obrazky/ikony/potion.png" alt="" data-size="line">.
* **Claimy, ochrana zvenku:** do cizího claimu nejde zvenku tlačit ani tahat bloky pístem <img src="../obrazky/ikony/piston.png" alt="" data-size="line">, natéct vodou nebo lávou ani střílet a vylévat dispenserem <img src="../obrazky/ikony/dispenser.png" alt="" data-size="line">. Hostilní mobové v claimech neničí bloky (enderman, zombie u dveří <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line">, wither).

### Změny
* **Spleef or Treat:** odměny 4× vyšší (1. místo 120, 2. 60, 3. 32, ostatní 12 Bonbónů).
* **Pumpkin Infection:** bossbar ukazuje počty hráčů jen ve tvém jazyce, během Výměny nepřepisuje návod.
* **Claimy:** flag „Mobové“ blokuje i slizy, ghasty, phantomy a divoké medvědy a krokodýly.

### Opravy
* **Claimy, truhly:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> šly otevřít zpoza hranice claimu, teď rozhoduje, kde truhla stojí.
* **Claimy, menu:** návštěvník v cizím claimu si neotevřel `/profil`, VIP pracovní stoly ani jiná menu.
* **Claimy, dveře:** <img src="../obrazky/ikony/oak_door.png" alt="" data-size="line"> měděné a bledě dubové dveře, poklopy <img src="../obrazky/ikony/oak_trapdoor.png" alt="" data-size="line"> a branky <img src="../obrazky/ikony/oak_fence_gate.png" alt="" data-size="line"> nebyly chráněné.
* **Claimy, entity:** loďky <img src="../obrazky/ikony/oak_boat.png" alt="" data-size="line"> a vozíky <img src="../obrazky/ikony/minecart.png" alt="" data-size="line"> šly rozbít, loďky, vozíky, stojany <img src="../obrazky/ikony/armor_stand.png" alt="" data-size="line">, obrazy <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> a rámečky <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> položit, obrazy zbourat šípem <img src="../obrazky/ikony/arrow.png" alt="" data-size="line"> nebo výbuchem, ze stojanů brát výbavu a pole rozšlapat.
* **Claimy, PvP:** v claimu se zapnutým PvP nešlo bít hráče bez povoleného útoku na entity.

Viz [Claimy](../hrani/claimy.md), [Jak vydělat](../ekonomika/jak-vydelat.md) a [Halloween minihry](../halloween/minihry.md).

---

## 2.8.0014 · 26. 10. 2026

### Nové
* **VIP, vlastní barva jména:** v `/profil` > Kosmetika > Barva jména můžeš kromě 11 barev zadat i vlastní hex (třeba `#FF8800`).
* **VIP, barva jména na jmenovce:** vybraná barva jména se ukazuje i nad hlavou, na jménu v jmenovce.
* **VIP, `/rtp`:** cooldown 30 s místo 60.
* **VIP, sneak peeky:** VIP vidí připravované updaty dřív než ostatní.
* **NPC na spawnu:** klik na odkaz „Podpoř nás zde!“ otevře `/vip`.
* **Wiki:** nová stránka [VIP](../vip/vyhody.md) se všemi výhodami.

### Opravy
* **VIP, barva jména:** vybraná barva se nezobrazovala, místo ní zůstávalo animované růžové jméno. Totéž platilo pro odznak ∞ u VIP navždy.

Viz [VIP](../vip/vyhody.md) a [Nameplaty](../zabava/nameplaty.md).

---

## 2.8.0013 · 25. 10. 2026

### Nové
* **Kosmetika, Velikost:** v `/profil` > Kosmetika můžeš být menší (0,85×) nebo větší (1,1×), každá za $60 000. Normální velikost je zdarma.
* **Nastavení, HD barvy obrazovek:** v `/nastaveni` si zapneš nebo vypneš resource pack, který obrazovkám dává víc barev.
* **Nastavení, Bez phantomů:** v `/nastaveni` si vypneš phantomy. Kvůli tobě se pak nespawnují, ani když dlouho nespíš.

### Opravy
* **Claimy:** zákaz interakce s bloky teď platí i pro tlačítka <img src="../obrazky/ikony/stone_button.png" alt="" data-size="line">, páky <img src="../obrazky/ikony/lever.png" alt="" data-size="line">, zvony <img src="../obrazky/ikony/bell.png" alt="" data-size="line"> a podobné bloky, a to s prázdnou rukou i s itemem. Dřív šlo s itemem v ruce kliknout na cokoliv a prázdná ruka hlásila zákaz stavění.
* **Kosmetika, stopa Noty:** zase se zobrazuje.

Viz [Profil](../hrani/profil.md), [Za co utrácet](../ekonomika/za-co-utracet.md), [Nastavení](../zaciname/nastaveni.md) a [Claimy](../hrani/claimy.md).

---

## 2.8.0012 · 18. 10. 2026

### Nové
* **VIP, Pracovní stoly:** v `/profil` (nebo `/stoly`) ponk <img src="../obrazky/ikony/crafting_table.png" alt="" data-size="line">, kovadlina <img src="../obrazky/ikony/anvil.png" alt="" data-size="line">, brusný kámen <img src="../obrazky/ikony/grindstone.png" alt="" data-size="line">, kovářský stůl <img src="../obrazky/ikony/smithing_table.png" alt="" data-size="line">, řezačka kamene <img src="../obrazky/ikony/stonecutter.png" alt="" data-size="line">, stav <img src="../obrazky/ikony/loom.png" alt="" data-size="line">, kartografický <img src="../obrazky/ikony/cartography_table.png" alt="" data-size="line"> a očarovací stůl <img src="../obrazky/ikony/enchanting_table.png" alt="" data-size="line">, truhla Enderu <img src="../obrazky/ikony/ender_chest.png" alt="" data-size="line">, pec <img src="../obrazky/ikony/furnace.png" alt="" data-size="line">, vysoká pec <img src="../obrazky/ikony/blast_furnace.png" alt="" data-size="line">, udírna <img src="../obrazky/ikony/smoker.png" alt="" data-size="line"> a varný stojan <img src="../obrazky/ikony/brewing_stand.png" alt="" data-size="line"> kdekoliv v SMP světech. Po zavření okna se ti všechno vrátí do inventáře.

### Změny
* **Pumpkin Infection, Návnada:** vydrží do konce hry, zničí ji jen úder lovce. Naživu max 3 naráz.
* **Pumpkin Infection, Výměna:** kamera se přesune vysoko nad tebe, kolečkem myši vybereš návnadu a pravým klikem se na ni přeneseš. Tvoje tělo mezitím stojí na místě a lovec tě může chytit. Levý klik nebo 15 s výběr zruší.
* **Pumpkin Infection:** kalhoty schovávačů nejdou sundat. Ukazatele poškození jsou ve hře vypnuté.
* **Spleef or Treat a Pumpkin Infection:** soul sand <img src="../obrazky/ikony/soul_sand.png" alt="" data-size="line"> nezpomaluje.

Viz [Halloween minihry](../halloween/minihry.md) a [Profil](../hrani/profil.md).

---

## 2.8.0011 · 14. 10. 2026

### Nové
* **Color Fury, nové zrady:** Záblesk (barva jen na půl vteřiny), Zpoždění (barva až v půlce odpočtu), Falešný poplach (v půlce se barva změní), Matoucí barva (název jinou barvou, platí slovo) a Cizí jazyk (název v cizím jazyce, platí barva písma).
* **Pumpkin Infection:** lovec má od začátku lovu nad sebou červený paprsek.

### Změny
* **Color Fury:** zrady chodí s vyššími koly častěji a od 10. kola i víc naráz.
* **Pumpkin Infection:** odměny zhruba 4× vyšší (přežití 1 za 6 s až 120, výhra +120, chycení +20, aktivní lovec +20, první lovec +40). Radar hráčů v Xaero's Minimap je ve hře vypnutý.
* **Pumpkin Hunt:** svítící zlatá dýně <img src="../obrazky/ikony/carved_pumpkin.png" alt="" data-size="line"> dává 4 body (dřív 3).

Viz [Halloween minihry](../halloween/minihry.md).

---

## 2.8.0010 · 12. 10. 2026

### Nové
* **Pumpkin Infection, Výměna** (2×, místo Kouřové bomby): po 7 s stání na místě tě přenese na tvou návnadu. Pohyb výměnu zruší a použití zůstane.
* **Pumpkin Infection:** schovávači mají kalhoty se Swift Sneak III a navzájem se vidí svítit (lovci to nevidí).
* **`/plates`:** nameplate Halloween (koupíš v Halloween obchodu).

### Změny
* **Pumpkin Infection:** hranice se začne stahovat po 4 minutách lovu (dřív 7). Návnada je postava s tvým skinem, při svícení má stejný obrys jako hráč. Výkřik rozsvítí i návnady.
* **Color Fury:** dlaždice, které při zradě „Mizející dlaždice“ nevydrží, jsou matné (terakota <img src="../obrazky/ikony/terracotta.png" alt="" data-size="line">). Bonus za každých 10 kol +2 Bonbóny (dřív +5).
* **Sbírka z jukeboxu:** <img src="../obrazky/ikony/jukebox.png" alt="" data-size="line"> počítá se do ní i disk Trick or Treat <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line">.

Viz [Halloween minihry](../halloween/minihry.md).

---

## 2.8.0009 · 11. 10. 2026

### Nové
* **Halloween 2026** (11. 10. – 2. 11.): Halloween lobby s NPC na spawnu, hledání dýní <img src="../obrazky/ikony/carved_pumpkin.png" alt="" data-size="line">, Bonbóny, 3 stánky a 5 miniher. Při prvním připojení dostaneš knihu <img src="../obrazky/ikony/written_book.png" alt="" data-size="line"> s přehledem a 25 Bonbónů do `/mail` (vyzvednout v Halloween lobby). Za nalezení všech dýní přijde do `/mail` hudební disk **Trick or Treat** <img src="../obrazky/ikony/nx_trick_or_treat_disc.png" alt="" data-size="line">. Viz [Přehled eventu](../halloween/prehled.md).

### Změny
* **Halloween světy:** nevytváří se hroby. Sedět (i na hráčích) jde jen v Halloween lobby.

---

## 2.8.0008 · 3. 10. 2026

### Změny
* **Výpisy v chatu mají jednotný vzhled:** `/baltop`, `/pttop`, `/pt`, `/balance`, `/vip`, `/ukoly`, `/value` a changelog. Barevný proužek podle tématu, top 3 v barvách medailí a tvoje pořadí dole.
* **`/baltop` a `/pttop`:** 10 hráčů na stránku a klikací šipky na další stránku. `/pt` ukazuje i tvoje pořadí.
* **Posílání peněz z `/profil`:** částka se zadává do okna místo do chatu.
* **Posílání peněz:** nejmenší částka je $1.
* **Zvířata** dostávají knockback jako vanilla zvířata. Krokodýli méně, jsou těžcí.

### Opravy
* **Posílání peněz z `/profil`** hlásilo „Hráč <none> není online“ a peníze se neposlaly.
* **WIT** (info o bloku, na který se díváš) se po změně dimenze nebo po připojení zapínal, i když byl v `/nastaveni` vypnutý.

---
## 2.8.0007 · 2. 10. 2026

### Nové
* **Sýr:** <img src="../obrazky/ikony/nx_cheese.png" alt="" data-size="line"> upeč kbelík mléka <img src="../obrazky/ikony/milk_bucket.png" alt="" data-size="line"> v peci <img src="../obrazky/ikony/furnace.png" alt="" data-size="line"> nebo udírně <img src="../obrazky/ikony/smoker.png" alt="" data-size="line">. Prázdný kbelík <img src="../obrazky/ikony/bucket.png" alt="" data-size="line"> zůstane v peci. Sýr dává 5 hladu <img src="../obrazky/ikony/hud_food.png" alt="" data-size="line"> a jde jím krmit a ochočit krysy. Advancement **Řekni sýr**. Viz [Zvířata](../custom-mobove/zvirata.md).

### Změny
* **Zvířata:** objevují se vzácněji. Medvědi a veverky už nežijí na pláních a loukách. Viz [Zvířata](../custom-mobove/zvirata.md).

### Opravy
* **Ochočená zvířata** se po návratu k nim měnila v psa se jménem zvířete. Teď mají správný model, opraví se i ta už rozbitá.
* **Mazlíček** nešel po návratu posadit klackem <img src="../obrazky/ikony/stick.png" alt="" data-size="line"> ani osedlat <img src="../obrazky/ikony/saddle.png" alt="" data-size="line">.
* **Bahenní krab** měl po zahrabání do písku přes sebe model červeného kraba.
* **Kubánský krokodýl:** chycení hráče do čelistí.

---
## 2.8.0006 · 1. 10. 2026

### Změny
* **Výkup:** cena už se neukazuje v popisku itemu (dělala ghost itemy v inventáři). Cenu ukáže `/value` a menu výkupu.

### Opravy
* **Zvířata se vůbec nespawnovala.** Teď se objevují kolem hráčů ve dne i v noci (světlušky jen v noci), jsou vzácná. Medvědi a veverky žijí jen v lesích, tajze a kopcích, ne na pláních. Zvíře se objeví jen v chunku, kde je nejvýš jeden jiný mob.

---

## 2.8.0005 · 1. 10. 2026

### Nové
* **Ekonomika:** $50 za každou hodinu hraní (AFK se nepočítá), automatické AFK po 5 minutách nečinnosti, **denní úkoly** (`/ukoly`, 3 denně, stejný úkol nejdřív za 7 dní) a peníze za vanilla advancementy ($25 / $60 / $150 podle rámečku, dřívější se vyplatí najednou). Viz [Ekonomika a peníze](../ekonomika/jak-vydelat.md).
* **Výkup u Výkupčího na spawnu** (`/vykup`): prodej věcí za peníze. Vyrobené věci mají cenu podle nejlevnějšího receptu, denní limit $150 za druh (aspoň 16, nejvýš 512 kusů), nad limit 10 % ceny. Cena je vidět rovnou v popisku itemu, `/value` ukáže cenu a zbytek limitu.
* **`/profil`** (`/profile`): menu se vším, co jde na SMP dělat. Viz [Profil](../hrani/profil.md).
* **Vylepšení:** domov ($750 +$250), claim ($2 500 +$1 500) a chunk ($250 +$50) navíc, každý další dražší. `/home` ukazuje, kolik domovů je z role a kolik dokoupených.
* **Pojištění** ($500): při příští smrti v SMP tě vrátí na spawn s věcmi i XP.
* **Veřejné warpy** (`/warp`, $100 za den, max. 60 dní, 3 na hráče): koule částic a odpočet na místě, prodloužit může kdokoliv.
* **Kosmetika:** 10 stop při chůzi ($4 000 – $10 000). Viz [Za co utrácet](../ekonomika/za-co-utracet.md).
* **Custom mobové, zvířata:** medvědi, pandy, krokodýli, krysy, veverky, kachny, krabi a světlušky. Dají se ochočit, na medvědovi a krokodýlovi se dá jezdit. Plus 4 nové advancementy. Viz [Zvířata](../custom-mobove/zvirata.md).

### Změny
* **`/vip`:** supporteři vidí stav předplatného (kolik měsíců, od kdy, další platba).
* **Výkon:** úprava nastavení serveru a skriptů kvůli lagu při víc hráčích online.

### Opravy
* **`/back`:** $300 se nestrhávalo. Teď se platí po odpočtu, když se teleport opravdu povede.
* **Tvůrci:** živý stream na YouTube se po další kontrole falešně „ukončil“, i když běžel.

---

## 2.8.0004b · 27. 9. 2026

### Nové
* **Tvůrci, Kick:** oznámení živého streamu na Kicku ve hře i na Discordu, za jménem zelené **● LIVE**.
* **Tvůrci na webu:** profil tvůrce se na webu aktualizuje sám (kanály, sledující, právě živě, LuigiSMP videa se zhlédnutími a délkou, záznamy streamů z YouTube, Twitche i Kicku). Stav živě a videa do ~3 minut, sledující a zhlédnutí jednou za hodinu.
* **`/tvurce popis <text>`:** popis tvůrce na webu (max. 120 znaků).

### Změny
* **Tvůrci:** oznámí se jen video nebo stream, který má v názvu, popisu nebo tagu **LuigiSMP** (i "Luigi SMP" nebo "#luigismp"). Video bez slova se ještě 24 h hlídá, stream se oznámí, jakmile slovo přibude do názvu.

### Opravy
* **Spawn:** blok položený v chráněné zóně zmizel z ruky. Teď v ruce zůstane.

---

## 2.8.0003b · 26. 9. 2026

### Nové
* **Tvůrci.** Vybraní hráči s YouTube nebo Twitchem mají oznámení o novém videu a živém streamu ve hře i na Discordu (název, popis, náhled, tlačítko). Kdo nebyl online, uvidí po připojení běžící stream a nejnovější video (do 7 dní), max. 3 oznámení. Zpráva o streamu na Discordu se každé ~3 minuty aktualizuje (diváci, název, hra) a po konci ukáže délku a nejvíc diváků.
* **● LIVE za jménem** v chatu i TABu po dobu streamu: YouTube červeně, Twitch fialově.

### Změny
* **Claimy:** `/claim tp` a `/claim setspawn` jen pro VIP. `/vip` to vypisuje mezi výhodami.
* **Claimy, teleport z `/claim list`:** míří na bod z `/claim setspawn`, pokud je nastavený.

### Opravy
* **Claimy:** tlačítko Teleport v `/claim list` teleportovalo i bez oprávnění.
* **Rock Bottom, moby:** životy podle rolí a pásem z 2.8.0002b se neuplatňovaly (elitní pavouk měl dál 8 HP). Teď platí.
* **Chat:** barva suffixu už nepřetéká do zprávy.

---

## 2.8.0002b · 26. 9. 2026

### Změny
* **Rock Bottom, moby:** životy a síla zásahu podle role moba a pásma místo tieru rudy. Role v 1. pásmu: pěšák 12 HP / 2,5, střelec 9–10 / 2, past a jed 10 / 1,5, léčitel 12 / 2, **Goblin Assassin 11 / 4** (rychlý, křehký), **Goblin Warrior 24 / 3,5** (tank), elity 36–40 / 4,5. Pásma: životy ×1,0 / 1,5 / 2,1 / 2,8, zásah ×1,0 / 1,2 / 1,45 / 1,7. Assassin má v každém pásmu méně životů než Warrior a elity jsou nejsilnější.
* **Rock Bottom, meče:** <img src="../obrazky/ikony/iron_sword.png" alt="" data-size="line"> poškození 4 · 4,5 · 5 · 6 · 6,5 · 7 · 8 (tier 1–7). Zlatý meč dřív dával jen 4 a byl slabší než železný. Meče se vymění samy, tier zůstává.
* **Rock Bottom:** rámečky <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> a obrazy <img src="../obrazky/ikony/painting.png" alt="" data-size="line"> nejde zbourat, vzít z nich item, vložit ho ani otočit.
* **Vylepšené truhly:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> z popisu zmizela věta „Polož a klikni pro otevření".

### Opravy
* **Vylepšené truhly:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> obsah se po zavření ztrácel. Teď se ukládá správně. Upgrade modulem <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line"> modul spotřebuje.
* **Rock Bottom, žebříček „Peníze celkem":** započítává se i úrok (dřív jen prodej u Bankéře).

---

## 2.8.0001b · 26. 9. 2026

### Nové
* **Vylepšené truhly 2.0.** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> Kapacita po stránkách po 45 místech: Měděná <img src="../obrazky/ikony/copper_ingot.png" alt="" data-size="line"> 45, Železná <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> 90, Zlatá <img src="../obrazky/ikony/gold_ingot.png" alt="" data-size="line"> 135, Diamantová <img src="../obrazky/ikony/diamond.png" alt="" data-size="line"> 180, Obsidiánová <img src="../obrazky/ikony/obsidian.png" alt="" data-size="line"> 225. Recepty upgrade modulů <img src="../obrazky/ikony/nx_chest_upgrade_copper.png" alt="" data-size="line"> jsou zapnuté. Otevřít ji může víc hráčů najednou. Hoppery <img src="../obrazky/ikony/hopper.png" alt="" data-size="line"> s nimi nefungují a s truhlou vedle se nespojí do dvojité.
* **`/pttop`**: top 10 hráčů podle odehraného času + tvoje pořadí.
* **Nastavení → Itemy na cedulích.** Shift + pravý klik na ceduli <img src="../obrazky/ikony/oak_sign.png" alt="" data-size="line"> položí item z ruky. Výchozí stav: vypnuto.
* **Rock Bottom, `/mp`:** nový řádek „Čas v Rock Bottom" a žebříček podle času v Top 10.

### Změny
* **Rock Bottom, těžba:** drobky rudy při vytěžení, jiskry u rud tier 6–9, 4 varianty zvuku (u vzácných rud 3), série těžby v action baru od 3 (žlutá od 10, zlatá od 25) s milníky na 10, 25 a 50. Obnovená ruda zajiskří.
* **Rock Bottom, menu:** zvuky při otevření, nákupu a prodeji. Prodej má 1–6 cinknutí podle částky, po prodeji se ukáže částka v action baru.
* **Rock Bottom, moby:** spawnují ve skupinách 9–15 bloků od hráče, častěji za zády, podle toho, jak moc těžíš. Typy se v jedné skupině míchají. Mobi u vzácnějších rud mají víc životů.
* **Lore vylepšených truhel:** <img src="../obrazky/ikony/chest.png" alt="" data-size="line"> kapacita podle nových čísel.

### Opravy
* **Rock Bottom, plný inventář:** výhry z gachy, Schopnosti, odměny z bosse a nákupy u Pašeráka, které se nevejdou, přijdou do `/mail`. Ruda a drop z mobů spadne k nohám. Dřív se takové itemy ztratily.
* **Claimy:** trusted hráč s právem stavět, ale bez práva bourat, už nemůže bourat ani nabírat kbelíkem <img src="../obrazky/ikony/bucket.png" alt="" data-size="line">.
* **Mušketa** <img src="../obrazky/ikony/nx_musket.png" alt="" data-size="line"> jde vložit do rámečku <img src="../obrazky/ikony/item_frame.png" alt="" data-size="line"> (dřív vystřelila).
* **Easter eggy:** klik na další egg už nehlásí „už máš".
