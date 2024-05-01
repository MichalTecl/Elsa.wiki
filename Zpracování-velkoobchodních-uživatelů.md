Uživatelské účty velkoodběratelů (VO) vznikají primárně ve Floxu. Odtud se pravidelným nočním jobem přenáší do Elsy a z Elsy do RayNetu.

## Mapování
Přenášejí se pouze následující pole:
* Název = ve Floxu Jméno, pokud je prázdné, používá se Email
* Kategorie = taková kategorie, která existuje v RayNetu a zároveň ji má přiřazenu zákazník ve Floxu (pole "Člen")
* IČO a DIČ se přenáší z polí IČ a DIČ ve Floxu
* Adresy:
  * Spravují se pouze dva typy adres: "Sídlo klienta", "Poslední doručovací adresa". Adresy s jiným názvem zůstávají v RN nedotčené
  * Sídlo klienta se bere z registrace klienta ve Floxu (dialog klienta, záložka "Adresa")
  * Poslední doručovací adresa je dor. adresa z nejnovější objednávky klienta
  * Přenáší se tato pole: Ulice, město, PSČ, telefon, email (v případě doručovací adresy je to e-mail kontaktní osoby, v případě primárná adresy je to e-mail z formuláře "Firma")

