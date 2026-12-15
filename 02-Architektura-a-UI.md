# 02 – Architektura a UI

## Struktura projektu

Kód je záměrně v několika málo souborech, aby se v něm dalo snadno vyznat.

| Soubor | Obsah |
|---|---|
| `MainActivity.kt` | jediná aktivita: `TabLayout` a přepínání fragmentů, odsazení od systémových lišt a klávesnice |
| `PrintFragment.kt` | záložka Tisk: vykreslení kroků, dialogy (řádek SO, operace, zásoby, další tisky) |
| `HistoryFragment.kt` | záložka Historie: seznam tisků, detail se ZPL, mazání |
| `TemplatesFragment.kt` | záložka Šablony: seznam a dialog pro vytvoření, úpravu a smazání |
| `Ui.kt` | sdílené UI věci: `RowAdapter` pro `RecyclerView`, zobrazení hlášky, potvrzení smazání |
| `Labels.kt` | `PackLabeler` (ViewModel) a logika štítků: výběr šablony, proměnné, tisk |
| `Data.kt` | Room: entity, DAO, databáze, demo data |
| `LabelView.kt` | vlastní `View`, které kreslí náhled štítku |

Zdroje v `res/`:

| Složka | Obsah |
|---|---|
| `layout/` | `activity_main`, `fragment_print`, `fragment_list` (společný pro Historii i Šablony), `item_row`, `item_cell`, `dialog_in_operation`, `dialog_template` |
| `values/`, `values-cs/`, `values-de/` | texty v angličtině (výchozí), češtině a němčině |
| `values/colors.xml`, `values-night/colors.xml` | barvy pro světlý a tmavý režim |
| `values/styles.xml`, `values/themes.xml` | styly karet, tlačítek, polí a téma Material 3 |
| `drawable/` | pozadí karet, buněk a hlášek (`bg_*.xml`) |

## Aktivita a fragmenty

`MainActivity` obsahuje jen `TabLayout` a `FragmentContainerView`. Výběr záložky vymění fragment:

```kotlin
binding.tabs.addOnTabSelectedListener(object : TabLayout.OnTabSelectedListener {
    override fun onTabSelected(tab: TabLayout.Tab) {
        show(when (tab.position) {
            1 -> HistoryFragment()
            2 -> TemplatesFragment()
            else -> PrintFragment()
        })
    }
    ...
})
```

Po otočení displeje systém fragment obnoví sám, aktivita jen znovu označí odpovídající záložku.

## ViewModel a stav obrazovky

Všechny tři fragmenty sdílejí jeden ViewModel `PackLabeler` (dědí z `AndroidViewModel`),
získaný přes aktivitu:

```kotlin
app = ViewModelProvider(requireActivity())[PackLabeler::class.java]
```

ViewModel přežije otočení displeje i změnu jazyka, takže se neztratí přihlášený operátor ani rozpracovaná zakázka.

Každá vlastnost stavu je `Delegates.observable`. Při změně zvýší čítač `changes` (`MutableStateFlow`)
a fragment se podle něj překreslí:

```kotlin
val changes = MutableStateFlow(0)
private fun <T> state(initial: T) = Delegates.observable(initial) { _, old, new -> if (old != new) changes.value++ }

var order by state<Order?>(null); private set
var message by state<String?>(null); private set
```

```kotlin
// PrintFragment
viewLifecycleOwner.lifecycleScope.launch { app.changes.collect { render() } }
```

Akce (spárování, hledání, tisk…) běží v `viewModelScope` přes pomocnou funkci `act`.
Ta zabrání dvěma akcím najednou a jakoukoli výjimku zobrazí jako chybovou hlášku:

```kotlin
private fun act(block: suspend () -> Unit) {
    if (working) return
    working = true
    viewModelScope.launch {
        try { block() }
        catch (e: Exception) { show(e.message ?: e.toString(), error = true) }
        finally { working = false }
    }
}
```

## View Binding

Všechny layouty se používají přes View Binding (`buildFeatures { viewBinding = true }`).
Fragmenty drží binding podle běžného vzoru a v `onDestroyView` ho uvolní:

```kotlin
private var _binding: FragmentListBinding? = null
private val binding get() = _binding!!
```

## RecyclerView

Historie i Šablony používají jeden obecný adaptér `RowAdapter<T>` z `Ui.kt`.
Fragment mu jen předá, co je nadpis, co detail a co se stane po klepnutí:

```kotlin
val adapter = RowAdapter<LabelTemplate>(
    title = { it.name },
    detail = { getString(R.string.template_detail, it.content.length) },
    onClick = { edit(it) },
)
```

Data přichází z Room jako `Flow`, takže se seznam po uložení nebo smazání obnoví sám.

## Dialogy

Dialogy jsou `MaterialAlertDialogBuilder`:

- výběr ze seznamu (`setItems`) – řádek SO, operace, šarže ze zásob,
- vlastní layout (`setView`) – úprava šablony, mezioperační štítek,
- potvrzení – smazání šablony nebo záznamu historie (`confirmDelete` v `Ui.kt`).

## Údaje o zakázce v buňkách

Údaje o nalezené zakázce se skládají do `GridLayout` se dvěma sloupci. Každá buňka je layout `item_cell.xml`
(popisek a hodnota). Mřížka se skládá znovu jen tehdy, když se údaje změní.

## Vzhled

- Téma **Material 3** (`Theme.Material3.DayNight.NoActionBar`) s vlastními barvami.
- Barvy jsou v `colors.xml` jako pojmenované tokeny (`paper`, `surface`, `ink`, `muted`, `primary`…),
  tmavý režim má vlastní hodnoty ve `values-night/colors.xml`.
- Opakované vlastnosti prvků jsou ve stylech (`styles.xml`), layouty tak zůstávají krátké.
- Velká tlačítka a pole kvůli ovládání na tabletu u balicího stolu (i v rukavicích).
- `enableEdgeToEdge()` a odsazení podle systémových lišt i klávesnice.

## Překlady

Všechny texty jsou v `strings.xml`, v kódu ani v layoutech není žádný napevno zapsaný text.

- `values/strings.xml` – angličtina (výchozí jazyk),
- `values-cs/strings.xml` – čeština,
- `values-de/strings.xml` – němčina.

V `build.gradle.kts` je zapnuté `generateLocaleConfig = true` a v `res/resources.properties`
je `unqualifiedResLocale=en-US`. Díky tomu jde jazyk aplikace přepnout v nastavení systému
(**Aplikace → PackLabeler → Jazyk**) bez změny jazyka celého telefonu.
