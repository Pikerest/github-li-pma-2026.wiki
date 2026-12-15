# PMA 2026 – semestrální projekt PackLabeler

Repozitář obsahuje úkoly z předmětu PMA (složky `MyApp…`) a hlavní semestrální projekt **`PMAPackLabeler`**.
Tato wiki popisuje semestrální projekt.

## O co jde

**PackLabeler** je Android aplikace pro balicí pracoviště ve výrobě. Operátor u balicího stolu:

1. spáruje tablet s pracovištěm (každé pracoviště má svoji tiskárnu štítků),
2. přihlásí se osobním číslem,
3. naskenuje nebo napíše číslo výrobní zakázky (WO) nebo prodejní objednávky (SO),
4. vytiskne štítky na krabice.

Aplikace sama vybere správnou šablonu štítku podle zákazníka, doplní do ní údaje (díl, množství, šarže, datum expirace,
čárový kód…) a pošle ji na tiskárnu Zebra. Každý tisk se uloží do historie.

Předlohou je skutečná aplikace, kterou používáme ve firmě (webová stránka nad databází výrobního systému).
Pro semestrální projekt je přepsaná jako **samostatná Android aplikace s lokální databází Room**,
všechny databázové operace probíhají přímo v aplikaci, bez serveru a bez API.

## Stránky wiki

| Stránka | Obsah |
|---|---|
| [01 Přehled a ovládání](01-Přehled-a-ovládání) | obrazovky, funkce, ukázkový postup krok za krokem, testovací data |
| [02 Architektura a UI](02-Architektura-a-UI) | struktura projektu, aktivita a fragmenty, ViewModel, View Binding, RecyclerView, dialogy, styly, překlady |
| [03 Databáze Room](03-Databáze-Room) | entity, DAO, Flow, transakce, naplnění demo daty, CRUD |
| [04 Tisk a náhled štítku](04-Tisk-a-náhled-štítku) | výběr šablony, proměnné v ZPL, tisk na Zebru, simulovaná tiskárna, vlastní View s náhledem |

## Technologie

- Kotlin, Android Studio, XML layouty + **View Binding**
- `minSdk 26`, `targetSdk 37`
- **Room 2.8.5** (KSP) – lokální SQLite databáze
- **Material Components 3** – TabLayout, dialogy, tlačítka, textová pole
- **ViewModel + Coroutines + Flow** – stav obrazovek a práce s databází mimo hlavní vlákno
- **SharedPreferences** – zapamatované pracoviště
- jazyky **angličtina** (výchozí), **čeština**, **němčina**; světlý i tmavý režim

## Spuštění

1. Otevřít složku `PMAPackLabeler` v Android Studiu a nechat proběhnout **Gradle Sync**.
2. Spustit na emulátoru nebo zařízení s Androidem 8.0 (API 26) a novějším.
3. Při prvním spuštění se databáze sama naplní demo daty. Postup ukázky je na stránce
   [01 Přehled a ovládání](01-Přehled-a-ovládání).
