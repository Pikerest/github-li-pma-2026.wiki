# 01 – Přehled a ovládání

Aplikace má tři záložky nahoře (`TabLayout`): **Tisk**, **Historie** a **Šablony**.

## Záložka Tisk

Obrazovka vede operátora krok za krokem. Vždy je vidět jen karta kroku, který je na řadě,
a kurzor sám přeskočí do pole dalšího kroku (do pole píše i čtečka čárových kódů, která se chová jako klávesnice).

| Krok | Karta | Co se děje |
|---|---|---|
| 1 | **Pracoviště** | zadání kódu pracoviště (7 znaků, např. `PACK002`). Aplikace si ho zapamatuje i po zavření. |
| 2 | **Operátor** | přihlášení osobním číslem. Tlačítkem *Změnit zařízení* jde spárování zrušit. |
| 3 | **Hledání** | přepínač **WO / SO**, číslo zakázky, tlačítko *Hledat*. U SO s více řádky se otevře výběr řádku. |
| 4 | **Zakázka** | údaje o zakázce v buňkách (díl, popis, zákazník, Ship-To, zákaznický díl, revize, expirace…) a vybraná šablona. U SO navíc šarže (LOT), datum výroby a expirace, výběr ze zásob a tlačítko *Výchozí*. U WO výběr operace. |
| 5 | **Tisk** | velikost balení, počet štítků (max. podle pracoviště), tlačítko **TISK** a *Další tisky* (mezioperační štítek). Po tisku se ukáže hláška a **náhled štítku**. |

Horní pruh ukazuje pracoviště, tiskárnu a přihlášeného operátora.

**Mezioperační štítek** (*Další tisky*) se tiskne na rozpracovaný materiál mezi operacemi.
Množství se volí tlačítky *Celé / ½ / ¼ / Vlastní* (zlomek velikosti balení nebo vlastní číslo).

### Kontroly při tisku

- počet štítků musí být 1 až maximum pracoviště,
- mezi dvěma tisky musí uplynout 10 s (ochrana proti dvojitému tisku),
- u SO musí být vyplněná šarže, platná data a nezáporné množství,
- každý štítek dostane jedinečné číslo z čítače `LabelID` (rezervuje se v transakci).

Chyby se zobrazují jako červená hláška pod formulářem, úspěch jako zelená.

## Záložka Historie

Seznam posledních 200 vytištěných štítků (`RecyclerView`): šablona, čas, pracoviště, operátor.
Klepnutím se otevře dialog s celým ZPL kódem štítku, odkud jde záznam smazat (s potvrzením).
Seznam se obnovuje sám (Room `Flow`).

## Záložka Šablony

Správa ZPL šablon štítků, plný **CRUD**:

- **Create** – tlačítko *Nová šablona*,
- **Read** – seznam šablon,
- **Update** – klepnutí na šablonu otevře dialog s názvem a ZPL kódem,
- **Delete** – tlačítko *Smazat* v dialogu, s potvrzením.

Název šablony musí být vyplněný a jedinečný.

## Ukázkový postup

1. Pracoviště: `PACK002` → *Spárovat* (tiskárna je simulovaná, viz [04 Tisk a náhled štítku](04-Tisk-a-náhled-štítku)).
2. Operátor: `01234` → *Přihlásit* (Jana Nováková).
3. WO: `1000001` → *Hledat*. Zobrazí se díl P-1001 pro zákazníka ACME a šablona `SM_CUST01`.
4. *Operace* → vybrat např. `30 Balení`.
5. Počet štítků `2` → **TISK**. Objeví se „2× SM_CUST01 odesláno na Zebra ZT410…“ a náhled štítku s čárovým kódem.
6. Záložka **Historie** – oba štítky jsou v seznamu, po klepnutí je vidět ZPL.
7. Zpět na Tisk, přepnout na **SO**, zadat `S100` → vybrat řádek 2. Šarže a data se předvyplní,
   *Ze zásob* nabídne šarže dílu ze skladu.
8. Záložka **Šablony** – otevřít `SM_CUST01`, upravit text, uložit; v dalším tisku se změna projeví.

Jazyk aplikace jde přepnout v **Nastavení systému → Aplikace → PackLabeler → Jazyk** (angličtina, čeština, němčina).

## Testovací data

Databáze se naplní při prvním spuštění (`Data.kt`, funkce `seedDemoData`). Údaje jsou smyšlené.

| Co | Hodnoty |
|---|---|
| Pracoviště | `PACK001` (bez tiskárny, štítky se jen uloží), `PACK002`, `PACK003`, `PACK004` (simulovaná tiskárna) |
| Operátoři | `01234`, `05678`, `01111`, `02222`, `03333`, `04444` |
| Díly | `P-1001` až `P-1010` |
| WO | `1000001` až `1000020` |
| SO | `S100` (2 řádky), `S200`–`S600`, `S700` (3 řádky), `S800`, `S900`, `S1000`, `S1100`, `S1200` |

Zakázky schválně pokrývají všechna pravidla výběru šablony:

| WO | Výsledná šablona | Proč |
|---|---|---|
| `1000001`, `1000018` | `SM_CUST01` | zákazník má vlastní šablonu i zákaznický díl |
| `1000009`, `1000010`, `1000013` | `SM_CUST05` | jiný zákazník s vlastní šablonou |
| `1000011`, `1000015` | `SM_CUST06` | dtto, čárový kód nese zákaznické číslo dílu |
| `1000002`, `1000014`, `1000020` | `SM_Generic` | zakázka bez prodejní objednávky |
| `1000006` | `SM_Generic` | zákazník bez rozšířeného štítku |
| `1000003`, `1000016` | `SM_SAMPLES` | vzorky (číslo začíná `Z`) |
| `1000004`, `1000017` | `SM_Semifinal` | polotovar (`SEMI`, `SF`) |
| `1000005` | `SM_Error` | zákazník nemá šablonu |
| `1000008` | `SM_Error3` | zákazník nemá zákaznický díl |
| `1000007` | `SM_ERROR4` | neznámá adresa Ship-To |

Chybové šablony se tisknou záměrně: v provozu se tak na balení hned pozná, že v datech něco chybí.

Pro obnovení demo dat stačí smazat data aplikace (Nastavení → Aplikace → PackLabeler → Úložiště → Vymazat data).
