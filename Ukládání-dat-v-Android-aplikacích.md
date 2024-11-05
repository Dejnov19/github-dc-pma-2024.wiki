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
}`

## 3. Externí úložiště (External Storage)
Externí úložiště umožňuje ukládání souborů, které mohou být přístupné i jinými aplikacemi. Vyžaduje specifická oprávnění od uživatele.

Klíčové vlastnosti:

Přístupné více aplikacemi.
Vyžaduje oprávnění pro čtení/zápis.
Příklad použití: