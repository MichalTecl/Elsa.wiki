## Inspektor
Automatizovaná pravidelná (1x denně) kontrola dat. Uživatelé, kteří mají aktivní příslušná oprávnění (todo link), vidí napanelu "Reporty" na úvodní obrazovce Elsy stav inspekcí ("usměvavý"/"mračivý" smajlík) a počet aktuálně nalezených problémů:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/5bb36ff5-bee0-49c3-9a45-1ae6050c1ddd)

Jednotlivé typy problémů jsou přiřazeny různým uživatelům. Je také možno nastavit předávání, kdy po určité době nečinnosti prvního uživatele je nalezený problém reportován dalším/u ze seznamu. Různé typy nalezených problémů nabízejí uživateli různé rychlé akce k řešení ve formě tlačítek:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/33bcedfa-e5ff-4490-9217-a58691eab198)

## Typy kontrol
* **Opuštěné XY** každý materiál může mít [nastavena kritéria](https://github.com/MichalTecl/Elsa/wiki/Materi%C3%A1l#nastaven%C3%AD-materi%C3%A1l%C5%AF-editor), podle kterých se detekují tzv. opuštěné šarže. 
* **Chybějící hmotnost produktu** byl objednán produkt, který nemá ve Floxu nastavenu hmotnost
![image](https://github.com/MichalTecl/Elsa/assets/10805704/1dcbb9b8-e2d8-4362-b556-cedaf10223bf)

* **Neznámý produkt v e-shopu** byl objednán produkt, pro který neexistuje v Else mapování na materiál (úpravy pomocí [XLS](https://github.com/MichalTecl/Elsa/wiki/Xls-Import-Export) "Mapování produktů e-shopu")
* **Materiály bez skupiny** nalezen materiál, který není přiřazen do žádné skupiny pro reporting (úpravy pomocí [XLS](https://github.com/MichalTecl/Elsa/wiki/Xls-Import-Export) "Skupiny produktů")
* **Nevyřízené objednávky** upozorňuje na objednávky, které jsou v některém z nastavených stavů déle než maximální počet dnů 

![image](https://github.com/MichalTecl/Elsa/assets/10805704/6ea791ae-e394-4aed-a13b-c79563fff6fb)

* **Duplicitní variabilní symbol** byla importována objednávka, jejíž VS již byl použit 
* **Nesouhlasící Číslo objednávky / VS / Č. předfaktury** byla importována objednávka, která nemá stejné hodnoty Číslo objednávky / VS / Č. předfaktury
* **Objednávky bez přiřazených šarží** objednávka byla vyřízena, ale nebyly přiřazeny šarže všem položkám (vyřízena mimo Elsu)
* **Změna platební metody** objednávka má být zaplacena kartou, ale byla nalezena platba na účet se shodným variabilním symbolem
* **Chybějící typ obchodu** aktivní prodejce nemá v CRM systému zvolený typ obchodu ([více](https://github.com/MichalTecl/Elsa/wiki/Zpracov%C3%A1n%C3%AD-velkoobchodn%C3%ADch-u%C5%BEivatel%C5%AF#aktivn%C3%AD-prodejce))
* **Chybějící adresa prodejny** aktivní prodejce má kamennou prodejnu, ale nemá v CRM systému žádnou adresu prodejny ([více](https://github.com/MichalTecl/Elsa/wiki/Zpracov%C3%A1n%C3%AD-velkoobchodn%C3%ADch-u%C5%BEivatel%C5%AF#aktivn%C3%AD-prodejce))
* **Nekompletní adresa prodejny** chybí některé povinné pole adresy prodejny ([více](https://github.com/MichalTecl/Elsa/wiki/Zpracov%C3%A1n%C3%AD-velkoobchodn%C3%ADch-u%C5%BEivatel%C5%AF#aktivn%C3%AD-prodejce))
* **Aktivní prodejce dlouho neobjednal** zbývá méně než jeden měsíc do vyřazení VO z [aktivních prodejců](https://github.com/MichalTecl/Elsa/wiki/Zpracov%C3%A1n%C3%AD-velkoobchodn%C3%ADch-u%C5%BEivatel%C5%AF#aktivn%C3%AD-prodejce)
* **Nepřímé náklady** nebyla zadána hodnota nepřímých nákladů pro aktuální měsíc
* **VO bez OZ** nalezen velkoodběratel, který nemá přiřazeného žádného obchodního zástupce (nutno upravit ve Floxu)

![image](https://github.com/MichalTecl/Elsa/assets/10805704/acf352f8-2b91-45d0-bb70-f859e982b28a)
