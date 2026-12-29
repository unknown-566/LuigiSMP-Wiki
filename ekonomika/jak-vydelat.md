# Ekonomika a peníze

Server má vlastní měnu na SMP mapě (Rock Bottom má [svoje vlastní peníze](../rock-bottom/zaklady.md), úplně samostatné).

| Příkaz | Co dělá |
|---|---|
| `/send <hráč> <částka>` | Pošle peníze jinému hráči |
| `/balance [hráč]` | Zůstatek (tvůj nebo cizí) |
| `/balancetop [stránka]` | Žebříček nejbohatších hráčů |
| `/ukoly` | Tvoje dnešní úkoly |
| `/vykup` | Výkup u Výkupčího na spawnu |
| `/value` | Kolik dostaneš za item v ruce |

Všechno najdeš i v menu [`/profil`](../hrani/profil.md). Za co peníze utratit, je na stránce [Za co utrácet](za-co-utracet.md).

## Jak vydělat

### Odehraný čas
Za každou **hodinu hraní** dostaneš **$50**. Čas, kdy jsi AFK, se nepočítá.

Když se **5 minut** nepohneš kamerou, neklikneš, nenapíšeš do chatu ani nepoužiješ příkaz, jsi automaticky AFK a ostatní to uvidí v chatu. Stačí se pohnout a AFK skončí.

### Denní úkoly (`/ukoly`)
Každý den dostaneš **3 úkoly**, každý jiného typu: těžba, zabíjení, rybaření, craftění, jídlo, chov, ochočení, enchantování a obchod s vesničany. Stejný úkol ti znovu nepřijde dřív než za 7 dní. Odměna je u každého úkolu napsaná.

- Úkoly se počítají jen v SMP (overworld, Nether, End).
- Bloky, které jsi sám položil, se po vytěžení nepočítají.
- Plodiny (pšenice <img src="../obrazky/ikony/wheat.png" alt="" data-size="line">, mrkev <img src="../obrazky/ikony/carrot.png" alt="" data-size="line">, brambory <img src="../obrazky/ikony/potato.png" alt="" data-size="line">, řepa <img src="../obrazky/ikony/beetroot.png" alt="" data-size="line">, nether wart <img src="../obrazky/ikony/nether_wart.png" alt="" data-size="line">, kakao <img src="../obrazky/ikony/cocoa_beans.png" alt="" data-size="line">) se počítají jen dozrálé.

### Advancementy
Za každý vanilla advancement dostaneš peníze podle rámečku:

| Rámeček | Odměna |
|---|---|
| obyčejný | $25 |
| cíl (goal) | $60 |
| výzva (challenge) | $150 |

Advancementy, které máš splněné z dřívějška, se ti vyplatí **najednou** při prvním připojení.

### Úkoly pro začátek

Když máš odehráno méně než 10 hodin, čeká na tebe pět jednorázových úkolů. Peníze přijdou samy po splnění a přehled ukáže `/checklist`.

| Úkol | Odměna |
|---|---|
| Nastav si domov (`/sethome`) | $200 |
| Zaber si claim (`/claim`) | $200 |
| Splň denní úkol (`/ukoly`) | $200 |
| Prodej něco Výkupčímu na spawnu | $200 |
| Odehraj 1 hodinu, AFK se nepočítá | $300 |
| Bonus za všech pět | $500 |

Dohromady je to **$1 600**.

## Výkup

U **Výkupčího** na spawnu prodáš věci za peníze. Klikni na něj (nebo napiš `/vykup`, když stojíš do 5 bloků od něj), dej věci do menu, uvidíš, kolik za ně dostaneš, a klikni na **Prodat**. Co výkupčí nebere, ti vrátí.

Výkupčí bere skoro všechno, co jde v survivalu získat: suroviny, bloky, rostliny, květiny <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, jídlo, nástroje <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line">, brnění <img src="../obrazky/ikony/iron_chestplate.png" alt="" data-size="line"> i vzácnosti jako elytra <img src="../obrazky/ikony/elytra.png" alt="" data-size="line"> nebo music disky <img src="../obrazky/ikony/music_disc_cat.png" alt="" data-size="line">.

**Ceny:**
- Suroviny (rudy, dřevo, květiny <img src="../obrazky/ikony/poppy.png" alt="" data-size="line">, jídlo z farem…) mají pevnou cenu. Rudy vytěžené se Silk Touch stojí tolik jako to, co by z nich padlo.
- Zoxidovaná a voskovaná měď stojí většinou víc než obyčejná. Měděná truhla je třeba za $15,6, voskovaná za $16,6 a zoxidovaná za $19,6, ostatní ceny jsou v [ceníku](cenik-vykupu.md).
- Beton <img src="../obrazky/ikony/white_concrete.png" alt="" data-size="line"> stojí stejně jako betonový prášek.
- Vyrobené věci mají cenu podle surovin z receptu, vždy podle **nejlevnějšího** receptu. Craftěním se tedy vydělat nedá.
- Nástroje <img src="../obrazky/ikony/iron_pickaxe.png" alt="" data-size="line"> a brnění <img src="../obrazky/ikony/iron_chestplate.png" alt="" data-size="line">: čím víc opotřebené, tím levnější.
- Výkupčí **nebere** věci se jménem, s enchanty, custom itemy, lektvary <img src="../obrazky/ikony/potion.png" alt="" data-size="line">, enchantované knihy <img src="../obrazky/ikony/enchanted_book.png" alt="" data-size="line"> ani plné shulkery <img src="../obrazky/ikony/shulker_box.png" alt="" data-size="line">.

**Cenu zjistíš** přes `/value` (item v ruce), rovnou v menu výkupu, kde vidíš, kolik dostaneš, nebo v [Ceníku výkupu](cenik-vykupu.md) se všemi věcmi.

**Denní limit:** u každého druhu věci můžeš denně prodat za **$150** (vždy aspoň 16 kusů, nejvýš 512 kusů). Co prodáš nad limit, vykoupí se jen za **10 %** ceny. Limit se obnovuje o půlnoci. Kolik ti zbývá, zjistíš přes `/value`.

## Objednávky (`/order`)

Obchod mezi hráči. Kdo něco potřebuje, vytvoří **objednávku**: vybere item, kolik kusů chce a kolik za kus zaplatí. Peníze se mu strhnou hned a čekají v objednávce.

- **Prodej:** v `/order` najdeš objednávky ostatních (řadit jde podle ceny za kus, novosti, počtu doručení…). Klikni na objednávku, vlož věci a peníze dostaneš hned.
- **Nákup:** v `/order` > **Tvoje objednávky** > **Nová objednávka**. Doručené věci si tam pak vybereš. Objednávku můžeš i zrušit, nevyužité peníze se ti vrátí.
- Objednávka vyprší po **7 dnech**.

`/orders` funguje stejně.

## Webshop

Server má i webshop pro reálné nákupy (kosmetika, VIP a podobně). Odkaz najdeš na webu serveru (`/web`), na VIP i přes `/vip`. Výhody VIP jsou na stránce [VIP](../vip/vyhody.md).
