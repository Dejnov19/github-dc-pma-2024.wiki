# Námět aplikace 
Jako námět aplikace byla zvolena oblíbená karetní hra Ring of Fire (někdy také nazývanou Kings cup) a to z důvodu, že velmi často se s přáteli nacházíme v situaci, kdy bychom si tuto hru rádi zahráli ale nemáme u sebe žádné karty. 

Princip hry je jednoduchý, do kruhu se rozprostřou žolíkové karty, které si postupně po směru hodinových ručiček vytahují hráči. Každá karta symbolizuje nějaký z úkolů (např. Q – označuje Question master, tedy žádný hráč nesmí odpovědět na žádnou otázku hráči, který jako poslední vytáhl kartu Q, jinak ho čeká trest). 
# Technologie 
Pro návrh hry byl zvolen programovací jazyk Kotlin v kombinaci se způsobem návrhu Jetpack Composed, zkráceně JC. Způsob návrhu skrze JC namísto původního XML byl zvolen z důvodu jednoduchosti, přehlednosti a modernějšího návrhu. Přestože je návrh skrze grafický designér jednodušší a rychlejší, tak pro složitější grafické prvky a animace je doporučován právě přístup skrze JC, podporující Material design 3 od firmy Google.
 
Pro ukládání dat je zvolena databáze Firebase, která je využita pro autentizaci uživatele a ukládání informací o hře a samotných uživatelích. 
# Rozvržení aplikace
Samotná aplikace je rozdělena na 7 samostatných aktivit zobrazených na diagramu níže 

![image](https://github.com/user-attachments/assets/b6f7290c-31b6-4ae7-88f1-b6002ae8fc3f)

# Databáze Firebase 
V databázi Firebase jsou použity dvě technologie. První z nich je autentizace, která je využita při registraci a přihlášení uživatele. Na základě emailu a hesla je uživateli povolen/zamítnut přístup do hlavní části aplikace a zároveň se přiřadí unikátní ID. 

![image](https://github.com/user-attachments/assets/436760cc-fe6e-4055-aebf-4e8c5ddacd62)

Druhou využitou technologií je Firestore Database, která slouží pro hlavní ukládání dat o uživatelích a jejich přátelích. Každý uživatel je uložen pod UID získáním během autentizace (přihlášení/registraci). Každý uživatel obsahuje informace o e-mailové adrese, jeho přezdívku, přátelé (skutečně zaregistrovaných uživatelích) a také je zde uložena informace o uměle vytvořených přátelích pro single-player.

![image](https://github.com/user-attachments/assets/68c674e1-5be1-4014-bc8d-7f41d8391181)
 
# Aktivity 
## Úvodní menu a herní menu 
Tyto dvě aktivity jsou velmi podobné a slouží především pro rozvětvení aplikace. Úvodní aktivita slouží pro výběr mezi registrací, přihlášením nebo končením aplikace. Důležitou částí úvodní aktivity je definice způsobu pohybu mezi jednotlivými aktivitami. Pro tento pohyb je využito způsobu objektu NavHost, který kromě samotného přepínání mezi aktivitami, umožňuje také vytvoření jejich fronty či jiných složitějších struktur. 

![image](https://github.com/user-attachments/assets/74b91c78-1e5d-4219-af19-039e172aef57)

Aktivita herního menu (tedy menu po úspěšném přihlášení/registraci) je obdobná úvodní aktivitě a umožňuje volbu mezi spuštěním hry nebo otevření menu přátel.

![image](https://github.com/user-attachments/assets/ecea79fa-f401-4e85-9762-0fbc8521259d) ![image](https://github.com/user-attachments/assets/ec6647e1-b8b1-406a-9068-9d97d9f3d72c)

## Registrace a přihlášení 
Aktivity pro přihlášení a registraci jsou taktéž podobné, liší se především ve způsobu komunikace s databází Firebase. Při registraci se kontroluje správnost polí a následně jsou data uložena do databáze. Při přihlášení se znovu kontroluje správnost polí a taktéž, jestli uživatel skutečně existuje v databázi pod zadanými údaji. Správnost emailu je zaručena databázi Firebase a zbylá pole nesmí zůstat prázdná, jinak vyskočí chybová hláška (Toast), že jsou prázdná pole.

![image](https://github.com/user-attachments/assets/2071245e-39a3-4e5c-861a-9b434008f020) ![image](https://github.com/user-attachments/assets/7a2b63bf-d8eb-4da1-a13f-03a94b47434e)

## Přidání umělých přátel 
Při stisknutí tlačítka Hrát v herním menu je přepnuto do aktivity umožňující přidat hráče, kteří si hru chtějí zahrát na jednom zařízení. Zde je možnost přidat nebo smazat libovolný počet hráčů, kteří se následně v herním menu každý tah střídají. Tyto uživatelé jsou přidáni do databáze jako „singleFriends“ typu list<string>, při každé nové hře s jinými uživateli je tento sloupec v databázi přepsán. Na následujícím snímku je vidět práce s databázi, kde je 
vždy uživatel na aktuálním zařízení (skrze autentizaci) propojen s informacemi, ke kterým má mít přístup pouze on: 

![image](https://github.com/user-attachments/assets/36509394-b3b2-43d7-99ca-be3978d4c99e) ![image](https://github.com/user-attachments/assets/828a4bdd-ad00-4ccd-89cb-bd3509aa8a59)

## Herni aktivita 
Tato aktivita již slouží pro samotnou hru, kdy je balík všech 52 karet (každá karta má svůj vlastní snímek) náhodně zamíchán. Následně je vybrán hráč, který hru začíná. Poté se hráči střídají, dokud nejsou z balíku sebrány všechny karty a hra je tím dokončena. Ve vrchní části je vždy červeně napsáno jméno hráče, kterému patří aktuální karta a musí tedy splnit úkol. Pod jménem je vypsán název pravidla s aktuálně vylosovanou kartou. Pod samotnou kartou je pak vidět počet vytažených/zbývajících karet. 

![image](https://github.com/user-attachments/assets/4dbd416e-23f5-4fb5-addb-2da9aeb60cb0) ![image](https://github.com/user-attachments/assets/c5de4cf5-9d17-4388-a6e0-1479c59565f3)


# Přidání skutečných přátel 
Poslední aktivitou je přidání skutečných přátel, tedy přátel, kteří prošli autentizací a mají založený svůj profil. V této aktivitě je seznam všech již aktuálně přidaných přátel a možnost přidat přátelé nové nebo odebrat stávající. Pro správné přidání přátel je nutné znát jejich přezdívku ve hře. Tato možnost ve hře zatím není plně využita, jelikož slouží především pro budoucí vytvoření multi-player verze hry, která bude umožňovat hráčům hrát na více zařízeních zároveň stejnou hru obdobně, jako tomu bylo u hry, kde byli přidáni umělý uživatelé. 

![image](https://github.com/user-attachments/assets/945309cf-fd49-49b7-8049-e6eb23e3c74b)

# Závěr 
Aplikace Ring of Fire je zaměřen na zjednodušení a modernizaci klasické karetní hry pomocí mobilního rozhraní. Využití technologie Kotlin a Jetpack Compose pro návrh aplikace umožňuje flexibilní a efektivní vývoj, zatímco Firebase poskytuje bezpečné ověřování a ukládání dat o uživatelských účtech. Aplikace je rozdělená na více aktivit, které umožňují jednoduché přepínání mezi funkcemi, jako je registrace, přihlášení a samotné hraní. Aplikace je též připravena na budoucí vývoj online multiplayeru. Tento přístup přináší uživatelům moderní, přehledné a snadno dostupné prostředí pro hraní populární společenské hry.