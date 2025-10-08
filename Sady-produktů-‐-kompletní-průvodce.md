# Jak vytvořit sadu produktů?

1. Vytvořit sadu jako produkt v E-Shopu

2. Stáhnout XLS v [Systém -> Nastavení -> Import / Export -> Definice sad](https://robotelsa.com/UI/Pages/Settings/SettingsPage.html) 
<img width="1369" height="290" alt="image" src="https://github.com/user-attachments/assets/c6d880d0-aa04-45c0-8b86-43d074d9b920" />

Význam sloupců:
* **Sada** Název sady tak, jak se jmenuje v e-shopu
* **Skupina** Systémový název skupiny, viditelný při balení 
* **Produkt v E-Shopu** produkt v sadě. Název tak, jak se jmenuje v e-shopu. Pro přesné znění názvu vč. označení varianty jít do [Systém -> Nastavení ->  Mapování produktů](https://robotelsa.com/UI/Pages/Settings/SettingsPage.html) (ano, načítá se dlouho) Zde vyhledat požadovaný produkt a zkopírovat název platné položky ve Floxu:
<img width="736" height="163" alt="image" src="https://github.com/user-attachments/assets/aefa259e-e389-426b-b041-0a9bc590cfaf" />

* **Zkratka pro balení** Takto uvidí zkrácené označení produktu baliči

* **Název skupiny pro zákaznice** Toto je název skupiny, který uvidí zákaznice ve výběru produktů sady na e-shopu (prázdné pro sady bez variabilních produktů)

* **Název produktu pro zákaznice** Toto je název produktu, který uvidí zákaznice ve výběru produktů sady na e-shopu (prázdné pro sady bez variabilních produktů)

<img width="1136" height="447" alt="image" src="https://github.com/user-attachments/assets/264f0a4a-401c-471e-8fd4-204cba45e04b" />

XLS vyplnit a nejlépe smazat všechny řádky, které se netýkají právě tvořené sady, aby nedošlo k nechtěné změně jiných sad. 

3. XLS vyplnit a nejlépe smazat všechny řádky, které se netýkají právě tvořené sady, aby nedošlo k nechtěné změně jiných sad. 
Uploadovat XLS do [Systém -> Nastavení -> Import / Export -> Definice sad](https://robotelsa.com/UI/Pages/Settings/SettingsPage.html)

***
**Pokud sada neobsahuje výběr produktů zákazníkem, je to takto kompletní, zbývá pouze otestování:** Na e-shopu objednat sadu, počkat 30 min, přesvědčit se, že v Else jde objednávku otevřít pro balení a sada v balení obsahuje správné produkty.
***

4. Pro přidání prvku pro výběr produktů v sadě do eshopu přejít na záložku [Systém -> Nastavení -> Mapování produktů](https://robotelsa.com/UI/Pages/Settings/SettingsPage.html) (ano, načítá se dlouho) a vyhledat požadovanou sadu (podle názvu v e-shopu). Kliknutím na symbol složky rozbalit: 

<img width="1019" height="325" alt="image" src="https://github.com/user-attachments/assets/7f3586b1-494c-4a47-8f3e-74063cb8ab6f" />

Zde je možno překontrolovat vazby produktů v sadě, ale hlavně kliknutím na modrou ikonu získat do clipboardu kód pro vložení do eshopu. 

5. V administraci e-shopu najít produkt sady, dlouhý popis přepnout do HTML režimu, na konec HTML vložit (ctrl+v) kód z kroku 4:
<img width="1283" height="827" alt="image" src="https://github.com/user-attachments/assets/724d68d3-59cf-4827-b7f0-b0f43e0a8403" />

6. **Otestovat - objednat sadu v mnoha variantách výběru produktů, po 30 minutách otevřít v Else objednávku pro balení a zkontrolovat funkčnost výběru položek**









