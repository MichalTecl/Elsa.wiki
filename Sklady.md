# Přehled zásob
Na hlavní stránce v sekci "Sklady" je link modulu "Přehled zásob". Přímo na hlavní stránce je signalizován případný nedostatek některých materiálů ikonou vykřičníku. Najetím myší na tuto ikonu je možné zobrazit přehled materiálů s nedostatečným množstvím:

![image](https://github.com/user-attachments/assets/b3a5ce66-0add-445d-9ae8-0604d3cc0fb6)


Uvnitř modulu je report zobrazující aktuální stavy zásob všech materiálů. Každý uživatel si může přiřazovat (symbolem "+") nebo odřazovat (symbol přeškrtnutého zvonečku) sledování jednotlivých druhů materiálů. Na každé záložce se zobrazuje počet materiálů s nedostatečným množstvím:

![image](https://github.com/user-attachments/assets/e2c113be-1af2-45b6-9366-a5669ab965bc)


V tabulce materiálů je možné kliknutím na název materiálu nebo číslo šarže otevřít přehled šarží s příslušným vyhledáváním, najetím myši na buňku sloupce "Minimum" se zobrazí ikonky pro editaci minimálního množství:

![image](https://github.com/user-attachments/assets/4506f7ab-e140-45fb-bc94-00ac732bd7a7)

V záložce "Suroviny" jsou navíc sloupce "Dodavatel" a "Objednáno". Na název dodavatele je možné kliknout, čímž se zobrazí kontaktní údaje daného dodavatele a vyfiltrují se zobrazené materiály na ty, které se odebírají od tohoto dodavatele. (Dodavatel se určuje podle dodavatele na poslední faktuře za každý materiál)

![image](https://github.com/user-attachments/assets/81dcf200-baf9-4b12-a99a-16a43356d5f7)


Sloupec "Objednáno" slouží k poznamenání data odeslání objednávky daného materiálu. Tím se přesune materiál s nedostatečným množstvím do méně závažného stavu a report tedy přehledně zobrazuje položky, které vyžadují pozornost. Po najetí myší na prázdné políčko sloupce "Objednáno" se zobrazí ikonka pro zadání data, nebo tlačítko "Dnes", kterým se zadá dnešní datum. Hodnota ve sloupci "Objednáno" platí do naskladnění šarže novější než je datum objednání.

![image](https://github.com/user-attachments/assets/44823fbc-20fe-4d00-b136-7b58558f5815)

Doba od objednání do naskladnění však může být limitována. Limit lze nastavit jako "Limit - max. počet dnů od objednání do naskladnění" v [editoru materiálu](https://github.com/MichalTecl/Elsa/wiki/Materi%C3%A1l#nastaven%C3%AD-materi%C3%A1l%C5%AF-editor) nebo na úrovni dodavatele ([Systém -> Data -> Dodavatelé](https://robotelsa.com/UI/Pages/SysData/SysDataPage.html)) nastavenu hodnotu "Počet dnů na doručení objednávky". Přednost má hodnota na úrovni materiálu, není-li nastavena, kontroluje se hodnota na úrovni dodavatele. Po uplynutí nastaveného limitu se záznam suroviny opět přesune do závažného stavu a ukáže se ikonka hodin:

![image](https://github.com/user-attachments/assets/34f32b3b-4f88-4d76-a457-89cbeb891d7a)

Najetím myší na buňku se zobrazí detailní informace o překročení času na dodání:

![image](https://github.com/user-attachments/assets/4ebae8c1-7fff-430b-a69f-43f3912e84fc)

Pokud je pro konkrétní objednávku třeba nastavit delší čekání na doručení, je to možné buď v Inspektorovi:

![image](https://github.com/user-attachments/assets/2e765bf2-4a9e-400f-bd8e-824920d5817c)

Nebo přímo v přehledu zásob ikonou kalendáře, která se objeví po najetí na řádek se surovinou po limitu:
![image](https://github.com/user-attachments/assets/fbe5263e-dd46-4352-8f18-38bb3e5e19d9")

Ručně nastyavený limit je potom možné smazat (i pro nastavení jiného) ikonou kalendáře s mínusem v přehledu zásob:
![image](https://github.com/user-attachments/assets/c2f2536f-6380-4d15-bc07-c54e3fc3285e)



K materiálům je možno připínat krátké poznámky:

![image](https://github.com/user-attachments/assets/4fcb697e-ca5d-4437-ab09-169cac3fc267)

Ikona bločku pro vložení/editaci poznámky se objeví po najetí myší na buňku s názvem materiálu.