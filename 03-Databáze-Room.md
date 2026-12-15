# 03 – Databáze Room

Všechna data jsou v lokální databázi **Room** (`packlabeler.db`). Celá databázová vrstva je v souboru `Data.kt`.

## Závislosti

`gradle/libs.versions.toml`:

```toml
[versions]
ksp = "2.3.15"
room = "2.8.5"

[libraries]
androidx-room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }

[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

`app/build.gradle.kts`:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.ksp)
}

dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)
}
```

KSP z anotací `@Entity`, `@Dao` a `@Database` vygeneruje implementaci databáze a DAO.

## Entity (tabulky)

Tabulky odpovídají tomu, co skutečná aplikace čte z výrobního systému, jen zjednodušeně.

| Entita | Klíč | Význam |
|---|---|---|
| `Device` | `code` | pracoviště: název, tiskárna, adresa tiskárny, max. počet štítků na jeden tisk |
| `Employee` | `id` | operátor (osobní číslo, jméno) |
| `Part` | `part` | díl: popis, revize, velikost balení, trvanlivost ve dnech, hmotnost, jednotka, místo výroby, země původu |
| `WorkOrder` | `lot` | výrobní zakázka: díl a odkaz na prodejní objednávku (`soJob`) |
| `Operation` | `lot` + `op` | operace výrobní zakázky (10 Lisování, 20 Kontrola…) |
| `SalesOrder` | `nbr` | prodejní objednávka: Ship-To, zákazník, PO, poznámka |
| `SoLine` | `nbr` + `line` | řádek prodejní objednávky: díl, PO řádku |
| `Address` | `addr` | adresa zákazníka: název, zkratka, rozšířený štítek ano/ne, kód dodavatele |
| `CustomerPart` | `part` + `customer` | zákaznické číslo dílu, popis, revize, poznámka |
| `Inventory` | `id` (auto) | zásoby na skladě: díl, sklad, lokace, šarže, stav, datum výroby a expirace, množství |
| `LabelTemplate` | `id` (auto) | ZPL šablona štítku (název, obsah) |
| `PrintLog` | `id` (auto) | historie tisku: pracoviště, operátor, šablona, hotové ZPL, čas |
| `Setting` | `name` | nastavení, zatím jen čítač čísel štítků `LabelID` |

Ukázka entity se složeným klíčem:

```kotlin
@Entity(primaryKeys = ["lot", "op"])
data class Operation(val lot: String, val op: String, val description: String)
```

## DAO

Jedno DAO `LabelDao` se všemi dotazy. Dotazy na jeden záznam jsou `suspend` funkce,
seznamy pro obrazovky vrací `Flow`, takže se UI po změně obnoví samo.

```kotlin
@Dao
abstract class LabelDao {
    @Query("SELECT * FROM WorkOrder WHERE lot = :lot") abstract suspend fun workOrder(lot: String): WorkOrder?
    @Query("SELECT * FROM SoLine WHERE nbr = :nbr ORDER BY line") abstract suspend fun soLines(nbr: String): List<SoLine>

    @Query("SELECT * FROM LabelTemplate ORDER BY name") abstract fun templates(): Flow<List<LabelTemplate>>
    @Upsert abstract suspend fun saveTemplate(template: LabelTemplate)
    @Delete abstract suspend fun deleteTemplate(template: LabelTemplate)

    @Query("SELECT * FROM PrintLog ORDER BY id DESC LIMIT 200") abstract fun prints(): Flow<List<PrintLog>>
    @Insert abstract suspend fun insertPrints(prints: List<PrintLog>)
    @Delete abstract suspend fun deletePrint(print: PrintLog)
    ...
}
```

### Transakce

Každý štítek dostane jedinečné číslo. Čítač se přečte a posune v jedné transakci,
aby dva tisky nikdy nedostaly stejná čísla:

```kotlin
@Transaction
open suspend fun reserveLabelIds(count: Int): Long? {
    val first = labelId() ?: return null
    setLabelId((first + count) % 100_000_000)
    return first
}
```

Proto je DAO `abstract class`, a ne `interface`: transakční metoda má vlastní tělo.

## Databáze

Jedna instance pro celou aplikaci (singleton):

```kotlin
@Database(entities = [Device::class, Employee::class, ..., Setting::class], version = 1, exportSchema = false)
abstract class LabelDb : RoomDatabase() {
    abstract fun dao(): LabelDao

    companion object {
        @Volatile private var instance: LabelDb? = null

        fun get(context: Context): LabelDb = instance ?: synchronized(this) {
            instance ?: Room.databaseBuilder(context.applicationContext, LabelDb::class.java, "packlabeler.db")
                .build().also { instance = it }
        }
    }
}
```

## Naplnění demo daty

Při startu ViewModel zkontroluje, jestli je databáze prázdná, a případně ji naplní:

```kotlin
init {
    act {
        if (dao.employeeCount() == 0) dao.seedDemoData()
        prefs.getString("device", null)?.let { device = dao.device(it) }
    }
}
```

`seedDemoData()` je v `Data.kt` a vkládá všechny tabulky jedním voláním `@Insert`.
Data jsou napsaná ručně tak, aby pokryla všechna pravidla výběru šablony (tabulka je na stránce
[01 Přehled a ovládání](01-Přehled-a-ovládání)). Po změně demo dat je potřeba smazat data aplikace,
protože se vkládají jen do prázdné databáze.

## CRUD v aplikaci

| Operace | Šablony | Historie tisku |
|---|---|---|
| Create | dialog *Nová šablona* → `saveTemplate` (`@Upsert`) | každý tisk → `insertPrints` |
| Read | `templates()` jako `Flow` | `prints()` jako `Flow` |
| Update | dialog po klepnutí → `saveTemplate` (`@Upsert`) | – (záznam historie se nemění) |
| Delete | *Smazat* + potvrzení → `deleteTemplate` | *Smazat* + potvrzení → `deletePrint` |

Ostatní tabulky (zakázky, díly, zákazníci…) aplikace jen čte. Ve skutečném provozu je plní výrobní systém.

## SharedPreferences

Spárované pracoviště se neukládá do databáze, ale do `SharedPreferences`.
Jde o jednu hodnotu nastavení tohoto zařízení, ne o data:

```kotlin
private val prefs = application.getSharedPreferences("packlabeler", Context.MODE_PRIVATE)
prefs.edit { putString("device", code) }
```

## Room vs. Room 3

Návod na wiki předmětu používá `androidx.room3`. Projekt používá stabilní `androidx.room` 2.8.5.
Pro to, co aplikace potřebuje (`@Entity`, `@Dao`, `@Database`, `Room.databaseBuilder`, `Flow`), se používají stejně,
liší se hlavně balíček v importech a závislostech. Room 3 je novější řada zaměřená i na Kotlin Multiplatform.
