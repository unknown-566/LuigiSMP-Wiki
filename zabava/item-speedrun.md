# Item Speedrun

Vylosuješ si item a snažíš se ho v novém světě sehnat co nejrychleji. Můžeš běžet sám na čas, nebo proti jinému hráči.

## Jak začít

1. Napiš `/isr`. Kolo ti vylosuje item.
2. Klikni na kolo pravým, nebo dej v chatu **[START]**.
3. Přeneseš se do světa speedrunu a máš 15 sekund na rozmyšlenou. Pak začne běžet čas.
4. Jakmile máš item u sebe, čas se zastaví a vrátíš se tam, odkud jsi přišel.

Spustit to jde jen v survivalu, když stojíš na zemi. V Rock Bottomu to nejde.

## Co se losuje

| Obtížnost | Jak často padne | Třeba |
|---|---|---|
| **Lehký** | 50 % | chleba <img src="../obrazky/ikony/bread.png" alt="" data-size="line">, pochodeň <img src="../obrazky/ikony/torch.png" alt="" data-size="line">, železný ingot <img src="../obrazky/ikony/iron_ingot.png" alt="" data-size="line"> |
| **Střední** | 30 % | kompas <img src="../obrazky/ikony/compass.png" alt="" data-size="line">, diamant <img src="../obrazky/ikony/diamond.png" alt="" data-size="line">, luk <img src="../obrazky/ikony/bow.png" alt="" data-size="line"> |
| **Těžký** | 20 % | dort <img src="../obrazky/ikony/cake.png" alt="" data-size="line">, jukebox <img src="../obrazky/ikony/jukebox.png" alt="" data-size="line">, zlaté jablko <img src="../obrazky/ikony/golden_apple.png" alt="" data-size="line"> |

Všechno jde sehnat v overworldu, portály ve světě speedrunu nefungují.

Když kolo zavřeš, item ti zůstane a příště dostaneš stejný.

### Reroll

Když se ti item nelíbí, vylosuj si jiný. Klikni na kolo levým, nebo napiš `/isr reroll`. Na každý běh máš aspoň **5 rerollů**, s vyšší [rolí za aktivitu](../zaciname/odmeny-za-aktivitu.md) víc. Znovu se doplní, jakmile běh začne. V souboji reroll není.

| Role | Rerolly na běh |
|---|---|
| Hráč, Aktivní hráč, Hodně aktivní hráč | 5 |
| Hraje hodně často, Je u mě v mrazáku | 10 |
| Pro Luigiho by vraždil, Luigiho osobní hitman | 25 |
| Král/ovna psaní, VÁŽNĚ VELKEJ FANOUŠEK | 50 |
| [VIP](../vip/vyhody.md) | neomezeně |

## Pravidla

- Začínáš s prázdným inventářem, plným zdravím a plným hladem. Tvoje věci počkají doma a dostaneš je zpátky.
- **Smrt ukončí běh.** O nic ze svého nepřijdeš.
- Když se odpojíš, běh skončí a po připojení budeš zase doma.
- Během běhu funguje jen `/isr` a soukromé zprávy. Ender chest <img src="../obrazky/ikony/ender_chest.png" alt="" data-size="line"> otevřít nejde.
- Co během běhu získáš, zůstane ve světě speedrunu. Po úspěšném běhu si můžeš jeden kus vylosovaného itemu odnést tlačítkem **[VYZVEDNOUT]** nebo přes `/isr claim`. Čeká na tebe, dokud neuspěješ v dalším běhu, pak ho nahradí nový item.

## Souboj

`/isr versus <hráč>` pošle pozvánku a soupeř má minutu na to, aby ji přijal. Oba dostanete stejný item a začínáte na stejném místě ve dvou stejných světech, takže se nepotkáte.

- Kdo má item první, vyhrává **$250**.
- Kdo umře, je ze souboje venku. Druhý běží dál a na výhru musí item pořád sehnat.
- Když to soupeř vzdá nebo se odpojí, vyhráváš, ale bez peněz.
- Advancementy se ti na dobu souboje vynulují, pak se vrátí.
- Čas ze souboje se do rekordů nepočítá.

## Příkazy

| Příkaz | Co dělá |
|---|---|
| `/isr` | Kolo s itemem |
| `/isr start`, `/isr cancel` | Spustí běh, zruší běh nebo zavře kolo |
| `/isr reroll` | Vylosuje jiný item (počet na běh je podle role, VIP neomezeně) |
| `/isr versus <hráč>`, `/isr accept` | Pozve na souboj, přijme pozvánku |
| `/isr claim` | Vyzvedne item z posledního běhu |
| `/isr top` | Žebříček hráčů podle počtu rekordů |
| `/isr top items`, `/isr top <item>` | Rekordy všech itemů, nebo jednoho |
| `/isr stats` | Tvoje běhy, rekordy a výhry |
