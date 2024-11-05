# Vývoj pro Android ‐ Ukládání dat
## Možnosti a principy ukládání dat pro Android aplikace
V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

### 1. SharedPreferences
Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference.

* Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace.
* Vhodné pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.
Příklad kódu pro SharedPreferences
`val sharedPref = getSharedPreferences("myPref", Context.MODE_PRIVATE)`
`val editor = sharedPref.edit()`
`editor.putString("username", "JohnDoe")`
`editor.apply()`

// Načtení dat
val username = sharedPref.getString("username", "defaultUsername")
`
### Vysvětlení:

getSharedPreferences("myPref", Context.MODE_PRIVATE): Získá instanci SharedPreferences. Data jsou uložena do souboru s názvem myPref, přístupného pouze této aplikaci.
editor.putString(): Umožňuje vložit hodnoty.
apply(): Změny zapíše asynchronně.
## 2. Interní úložiště
Ukládání dat v soukromém úložišti aplikace.

Bezpečné úložiště: Data jsou dostupná pouze aplikaci.
Data jsou smazána při odinstalaci aplikace.
Příklad kódu