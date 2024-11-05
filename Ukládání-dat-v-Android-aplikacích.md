# Vývoj pro Android ‐ Ukládání dat

## 1. SharedPreferences
...

## 2. Interní úložiště (Internal Storage)
Interní úložiště umožňuje ukládání souborů, které jsou přístupné pouze aplikaci, a jsou odstraněny při odinstalaci.

### Klíčové vlastnosti:

Bezpečné ukládání dat, nepřístupné pro jiné aplikace.
Vhodné pro citlivé informace.

### Příklad použití:
```val filename = "exampleFile.txt"
val fileContents = "Hello, world!"
context.openFileOutput(filename, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}

// Načtení dat
val content = context.openFileInput(filename).bufferedReader().useLines { lines ->
    lines.joinToString("\n")
}
```

## 3. Externí úložiště (External Storage)
Externí úložiště umožňuje ukládání souborů, které mohou být přístupné i jinými aplikacemi. Vyžaduje specifická oprávnění od uživatele.

Klíčové vlastnosti:

Přístupné více aplikacemi.
Vyžaduje oprávnění pro čtení/zápis.

### Příklad použití:
```val file = File(context.getExternalFilesDir(null), "example.txt")
file.writeText("Hello, external world!")

// Čtení dat
val content = file.readText()
```
## 4. SQLite
SQLite je vestavěná relační databáze pro ukládání strukturovaných dat.

### Klíčové vlastnosti:

Vhodné pro komplexní a strukturovaná data.
Vyžaduje správu pomocí SQL dotazů.

### Příklad použití:
```class DatabaseHelper(context: Context) : SQLiteOpenHelper(context, "MyDatabase", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS users")
        onCreate(db)
    }
}
```
## 5. Room Database
Room je vyšší úroveň abstrakce nad SQLite s podporou ORM (Object-Relational Mapping).

### Klíčové vlastnosti:

Zjednodušuje práci s databází.
Podporuje kontrolu dotazů při kompilaci.

### Příklad použití:
```@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int,
    val name: String,
    val age: Int
)

@Dao
interface UserDao {
    @Insert
    suspend fun insertUser(user: User)

    @Query("SELECT * FROM users")
    suspend fun getAllUsers(): List<User>
}

@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```
## 6. Content Providers
Content Providers umožňují sdílení dat mezi aplikacemi.

### Klíčové vlastnosti:

Používá se k poskytování dat více aplikacím.
Standardní API pro přístup k datům, jako jsou kontakty nebo galerie.

## 7. DataStore
DataStore je moderní náhrada za SharedPreferences, která využívá principy Kotlin Coroutines a Flow.

### Klíčové vlastnosti:

Zajišťuje asynchronní a bezpečné ukládání dat.
Vhodné pro ukládání jednoduchých dat a preferencí.

### Příklad použití:
```val dataStore = context.createDataStore(name = "settings")

val EXAMPLE_KEY = preferencesKey<String>("example_key")
runBlocking {
    dataStore.edit { settings ->
        settings[EXAMPLE_KEY] = "Hello DataStore"
    }
}
```
## 8. Ukládání dat v cloudu (např. Firebase)
Firebase umožňuje ukládání dat v cloudu, což je ideální pro synchronizaci dat mezi zařízeními.

### Klíčové vlastnosti:

Realtime synchronizace dat.
Podpora offline režimu.

### Příklad použití:
```val db = FirebaseFirestore.getInstance()
val user = hashMapOf("name" to "Charlie", "age" to 28)
db.collection("users").add(user)
    .addOnSuccessListener { documentReference -> 
        Log.d("Firebase", "DocumentSnapshot added with ID: ${documentReference.id}")
    }
    .addOnFailureListener { e ->
        Log.w("Firebase", "Error adding document", e)
    }
```
