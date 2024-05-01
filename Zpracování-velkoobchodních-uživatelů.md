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
  * Přenáší se tato pole: Ulice, město, PSČ, telefon, email (v případě doručovací adresy je to e-mail kontaktní osoby, v případě primární adresy je to e-mail z formuláře "Firma")

## Aktivní prodejce
Za "aktivního prodejce" Elsa považuje takového VO, který učinil alespoň dvě objednávky, z nichž alespoň jedna byla v posledních pěti měsících. U aktivních prodejců je očekáváno nastavení polí "E-Shop" a/nebo "Kamenný obchod" v RayNetu:
![image](https://github.com/MichalTecl/Elsa/assets/10805704/1f499e23-aa10-4107-85a6-c011b0dc7543)

