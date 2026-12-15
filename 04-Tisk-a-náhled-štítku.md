# 04 – Tisk a náhled štítku

Štítky se tisknou na průmyslové tiskárny **Zebra**. Ty dostávají štítek jako text v jazyce **ZPL**
(Zebra Programming Language), např.:

```
^XA                         začátek štítku
^FO30,25^A0N,40,40^FDACME^FS    text „ACME“ na pozici 30,25, výška písma 40 bodů
^FO30,442^BCN,70,Y,N,N^FDLS0003E8^FS    čárový kód Code 128 vysoký 70 bodů
^XZ                         konec štítku
```

Logika tisku je v `Labels.kt`, náhled v `LabelView.kt`.

## 1. Výběr šablony

Šablona se vybírá podle zakázky ve stejném pořadí podmínek jako v původní firemní aplikaci:

```kotlin
fun workOrderTemplate(soJob: String, so: SalesOrder?, address: Address?, shipTemplateExists: Boolean, customerPartExists: Boolean): String {
    val semi = soJob.lowercase().let { "semi" in it || "sf" in it || "polo" in it }
    return when {
        soJob.isBlank() -> GENERIC                    // zakázka bez objednávky
        soJob.startsWith("Z", ignoreCase = true) -> SAMPLE   // vzorky
        so == null -> if (semi) SEMIFINAL else GENERIC
        address == null -> ERROR4                     // neznámá adresa
        !address.extended -> GENERIC                  // zákazník bez vlastního štítku
        semi -> SEMIFINAL                             // polotovar
        else -> salesOrderTemplate(so.shipTo, shipTemplateExists, customerPartExists)
    }
}

fun salesOrderTemplate(shipTo: String, shipTemplateExists: Boolean, customerPartExists: Boolean) = when {
    !shipTemplateExists -> ERROR       // zákazník nemá šablonu
    !customerPartExists -> ERROR3      // díl nemá zákaznické číslo
    else -> "SM_$shipTo"               // šablona zákazníka, např. SM_CUST01
}
```

Funkce jsou čisté (bez databáze), všechny potřebné údaje jim předá ViewModel.

## 2. Doplnění proměnných

Šablona obsahuje proměnné ve tvaru `$X$`. Funkce `labelValues` připraví jejich hodnoty a `fill` je dosadí.
Neznámou proměnnou nechá beze změny.

```kotlin
private val placeholder = Regex("""\$([A-Z]+)\$""")
fun fill(template: String, values: Map<String, String>) =
    placeholder.replace(template) { values[it.groupValues[1]] ?: it.value }
```

Nejpoužívanější proměnné:

| Proměnná | Hodnota |
|---|---|
| `$A$` | číslo zakázky (WO nebo SO) |
| `$P$`, `$VL$` | číslo dílu, revize dílu |
| `$K$`, `$C$`, `$V$` | zákaznické číslo dílu, popis, revize |
| `$Q$`, `$UM$` | množství, jednotka |
| `$L$` | šarže (LOT) |
| `$D$`, `$E$` | datum výroby a expirace `yyyyMMdd` |
| `$EW$`, `$DX$` | rok a týden expirace / výroby |
| `$PO$` | číslo objednávky zákazníka |
| `$T$` | náš kód dodavatele u zákazníka |
| `$SH$`, `$RM$` | Ship-To, poznámka k objednávce |
| `$NW$`, `$ML$`, `$CO$` | hmotnost, místo výroby, země původu |
| `$R$` | jedinečné číslo štítku (`LS` + šestnáctkově `LabelID`) – obsah čárového kódu |
| `$EM$`, `$OP$` | operátor a operace (mezioperační štítek) |

## 3. Průběh tisku

Funkce `print` ve ViewModelu:

1. zkontroluje pracoviště, operátora a počet štítků (1 až maximum pracoviště),
2. ohlídá 10 s mezi tisky (ochrana proti dvojitému klepnutí),
3. načte šablonu z databáze,
4. v transakci zarezervuje čísla štítků (`reserveLabelIds`),
5. pro každý štítek doplní proměnné,
6. uloží štítky do historie (`PrintLog`),
7. první štítek nastaví jako náhled,
8. pošle štítky na tiskárnu.

Pracoviště bez tiskárny (`PACK001`) štítky jen uloží do historie.

## 4. Odeslání na tiskárnu

Tiskárna Zebra přijímá ZPL přímo přes síť na **TCP port 9100**. Odeslání běží mimo hlavní vlákno
(`Dispatchers.IO`) a má 5s timeout, takže nedostupná tiskárna aplikaci nezasekne:

```kotlin
fun sendToPrinter(address: String, labels: List<String>) {
    if (address.equals("demo", ignoreCase = true)) {   // simulovaná tiskárna pro ukázku
        Thread.sleep(500)
        return
    }
    val host = address.substringBefore(':')
    val port = address.substringAfter(':', "9100").toIntOrNull() ?: 9100
    Socket().use { socket ->
        socket.connect(InetSocketAddress(host, port), 5_000)
        socket.soTimeout = 5_000
        val output = socket.getOutputStream()
        labels.forEach { output.write("$it\n".toByteArray(Charsets.US_ASCII)) }
        output.flush()
    }
}
```

Chyba spojení (`IOException`) se zobrazí jako srozumitelná hláška s adresou tiskárny.

**Simulovaná tiskárna:** demo pracoviště mají jako adresu tiskárny `demo`. Tisk se pak jen simuluje
a aplikace hlásí „odesláno“. Pro skutečnou tiskárnu stačí v `Data.kt` u pracoviště nastavit adresu
`IP:9100` (a smazat data aplikace, aby se demo data nahrála znovu).

## 5. Náhled štítku – vlastní View

Po tisku se místo ZPL textu zobrazí **nakreslený štítek**. Dělá to vlastní komponenta `LabelView`
(dědí z `View`), použitá přímo v layoutu:

```xml
<com.example.pma_packlabeler.LabelView
    android:id="@+id/labelPreview"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:visibility="gone" />
```

```kotlin
labelPreview.isVisible = app.preview != null
labelPreview.zpl = app.preview
```

Jak funguje:

1. **Rozklad ZPL** – regulární výraz rozdělí text na příkazy. Zpracují se ty, které používají šablony:
   `^FO` (pozice), `^CF` a `^A0` (velikost písma), `^FD` (text), `^BC` (čárový kód), `^BY` (šířka čar),
   `^GB` (rámeček), `^FS` (konec pole). Ostatní příkazy se ignorují.
2. **Rozměr** – štítek je 4" široký, při rozlišení 203 dpi to je 812 bodů. `onMeasure` vezme šířku obrazovky
   a výšku dopočítá podle nejnižšího prvku na štítku.
3. **Kreslení** – `onDraw` nakreslí bílý štítek se zaobleným okrajem, přepočítá body tiskárny na pixely
   (`canvas.scale`) a vykreslí texty, rámečky a čárové kódy pomocí `Canvas` a `Paint`.
4. **Čárový kód Code 128** – kód se skutečně zakóduje (znaková sada B): startovní znak, data,
   kontrolní znak (modulo 103) a stop znak. Každý znak je vzor šesti šířek čar a mezer z tabulky 106 vzorů,
   takže náhled není jen obrázek čar, ale skutečně zakódovaný obsah štítku.

```kotlin
fun code128(data: String): List<Int> {
    val values = data.map { (it.code - 32).coerceIn(0, 95) }
    val check = (104 + values.withIndex().sumOf { (i, v) -> (i + 1) * v }) % 103
    return (listOf(104) + values + check).flatMap { value -> PATTERNS[value].map { it - '0' } } + STOP
}
```

Pro čtečky obrazovky má náhled nastavený `contentDescription` s texty štítku.

Celý ZPL kód zůstává k dispozici v záložce **Historie** po klepnutí na záznam.
