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

# Registrace a přihlášení 
# Přidání umělých přátel 
# Herni aktivita 
# Přidání skutečných přátel 
# Závěr 
