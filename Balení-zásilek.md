## Aktivace
Modul pro balení objednávek se otevře po zadání posledních alespoň třech znaků z čísla objednávky (pokud by poslední tři znaky neodpovídaly jen jedné objednávce ve stavu "Uhrazeno", je třeba zadat celé číslo objednávky).

## Postup balení
V počátečním stavu jsou všechny položky objednávky označeny symbolem červeného otazníku, který znamená neřiřazenou šarži:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/285f9c7d-2ca8-43a0-9c90-0b622d221444)

Pro to, aby mohla být zásilka v systému označena jako odeslaná, je třeba vyplnuit u všech položek číslo šarže (příp. čísla šarží), které se do dané objednávky skutečně zabalí. Pro zadání šarže je třeba kliknout na ikonu otazníku a vyplnit tři poslední čísla šarže, která je balena:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/e2888904-786f-403e-a04e-49cfad9bacf6)
 
Po potvrzení zadání klávesou Enter proběhne validace (existence šarže a dostupnost potřebného množství), pokud je vše v pořádku, nastaví se zadaná šarže pro daný produkt jako default. To znamená, že stejné číslo šarže bude u stejného produktu vždy předvyplněno, dokud dostupné množství neklesne na 0, nebo uživatel číslo šarže ručně nezmění.

V případě položky objednávky o více kusech je možné položku složit z více šarží:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/28b89a7d-6aa8-483b-823c-9e3a67652644)

Pokud jsou všem položkám objednávky nastaveny šarže (a objednávka byla fyzicky zabalena), je možné tlačítkem "Zabaleno" objednávku označit jako zabalenou. Objednávka bude označena jako zabalená v ERP systému (zdrojový ERP, ve kterém bude objednávka také vypořádána, je vždy vypsán v pravém horním rohu nad položkami objednávky):

![image](https://github.com/MichalTecl/Elsa/assets/10805704/5aa3e1d6-dd00-4bc4-835b-615a68fc073e)

## Režim "Checklist"
Pro lepší přehlednost při balení větších objednávek je možné aktivovat tzv. režim checklist:
![image](https://github.com/MichalTecl/Elsa/assets/10805704/5089d99f-230e-4de1-aeb8-5397337aae72)
Pokud je tento režim ktivní, je u každé položky objednávky zobrazeno zaškrtávací políčko, jehož zaškrtnutím si obsluha může označit položky jako vložené do aktuálně zpracovávané zásilky. Režim checklist lze zapnout a vypnout výše zobrazenou ikonou. Automaticky se aktivuje pro objednávky s deseti a více položkami. Stav zaškrtnutí se ukládá do paměti prohlížeče po dobu 3 dnů. 





 
