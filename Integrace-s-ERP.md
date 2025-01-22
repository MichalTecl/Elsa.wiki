# Mapování produktů E-shopů na materiály v Else
Propojit produkty E-Shopu s materiály v Else je možné hromadně pomocí [XLS importu](https://github.com/MichalTecl/Elsa/wiki/Xls-Import-Export/_edit#mapov%C3%A1n%C3%AD-produkt%C5%AF-e-shopu). Pro bezpečnější a přehlednější práci je ale lépe použít grafické rozhraní ([Systém -> Nastavení -> Mapování produktů](https://robotelsa.com/UI/Pages/Settings/SettingsPage.html))

![image](https://github.com/user-attachments/assets/e8ca9621-3004-4c19-8ee7-758cd095415a)

Každá položka v seznamu představuje propojení mezi materiálem v Else (levá strana výrazu) a produktem (či produkty) v E-Shopu (pravá strana). Chybějící prvek mapování je znázorněn křížkem v kolečku, případné vícenásobné mapování - tj. několik produktů e-shopu představuje jeden materiál v Else (opačná situace s mnoha materiály připojenými na jeden produkt není povolená) je znázorněno číslem v závorce.

Položku, která má materiál, lze rozkliknout pro detailní zobrazení:
![image](https://github.com/user-attachments/assets/9c4ed174-316c-472f-8aa9-85a3c909cbb0)

V detainím zobrazení lze připojovat a odpojovat produkty a vidět základní statistiky vztažené k produktu - celkový počet objednávek produktu a datum poslední objednávky. **Tyto údaje jsou spočítány pouze za poslední dva roky.**

Pokud nemá materiál žádný připojený produkt, může být kliknutím na ikonu přeškrtnutého oka zneviditelněn. **Zneviditelnění materiálu je platné napříč systémem!** Znovu zviditelnit materiál lze v [editoru materiálů](https://github.com/MichalTecl/Elsa/wiki/Materi%C3%A1l#nastaven%C3%AD-materi%C3%A1l%C5%AF-editor) 


***


Kromě propojení materiálu s produkty v detailním zobrazení (ikona plus, objeví se textové pole s našeptávačem, po výběru produktu tlačítko pro uložení) lze také využít režim "puzzle":

1. Při najetí myší na položku, která není kompletní ( = chybí materiál nebo produkt), se objeví ikonka dílku puzzle:
![image](https://github.com/user-attachments/assets/9ce917f2-ad2f-4fb9-ab6c-efbf06ac3ed6)

2. Po kliknutí na ikonku puzzle se objeví zelená ikonka u všech nekompletních položek, které je možné propojit s položkou zvolenou v kroku 1:
![image](https://github.com/user-attachments/assets/f65e5166-f318-473c-b7bf-61f88c2de427)
(Na vybranou položku upozorňuje banner v horní části obrazovky; tam lze také výběr zrušit)

3. Kliknutím na některý zelený dílek se položky propojí.


***

Pro rychlejší odezvu se seznam produktů z e-shopu stahuje pouze jednou za několik hodin. Pokud je třeba do Elsy dostat změny provedené v ERP, lze vynutit stažení aktuálního seznamu produktů tlačítkem "Načíst produkty z Floxu"

