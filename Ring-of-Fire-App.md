# Námět aplikace 
Jako námět aplikace jsem si zvolil oblíbenou karetní hru Ring of Fire (někdy také nazývanou Kings cup) a to z důvodu, že velmi často se s přáteli nacházíme v situaci, kdy bychom si hru rádi zahráli ale nemáme u sebe karty. Princip hry je jednoduchý, do kruhu 
jsou rozprostřeny žolíkové karty, které jsou postupně po směru hodinových ručiček vytaženy hráči. Každá karta symbolizuje nějaký z úkolů (např. Q – označuje Question master, tedy žádný hráč nesmí odpovědět na žádnou otázku hráči, který jako poslední vytáhl kartu Q, jinak ho čeká trest). 
# Technologie 
Pro návrh hry jsem si zvolil programovací jazyk Kotlin v kombinaci se způsobem návrhu Jetpack Composed, zkráceně JC. Způsob návrhu skrze JC namísto původního XML jsem si zvolil z důvodu jednoduchosti, přehlednosti a modernějšího návrhu. Přestože je návrh skrze grafický designér 
jednodušší a rychlejší, tak pro složitější grafické prvky a animace je doporučován právě přístup skrze JC, podporující Material design 3 od firmy Google. 
Pro ukládání dat jsem si zvolil databázi Firebase, kterou jsem využil pro autentizaci uživatele a ukládání informací o hře a samotných uživatelích. 
# Rozvržení aplikace
Samotná aplikace je rozdělena na 7 samostatných aktivit zobrazených na diagramu níže 

![image](https://github.com/user-attachments/assets/b6f7290c-31b6-4ae7-88f1-b6002ae8fc3f)

# Databáze Firebase 
V databázi Firebase jsou zvolené dvě technologie. První z nich je autentizace, kterou je využita při registraci a přihlášení uživatele. Na základě emailu a hesla je uživateli povolen/zamítnut přístup do hlavní části aplikace a zároveň přiřazení unikátní ID. 
# Aktivity 
# Registrace a přihlášení 
# Přidání umělých přátel 
# Herni aktivita 
# Přidání skutečných přátel 
# Závěr 
