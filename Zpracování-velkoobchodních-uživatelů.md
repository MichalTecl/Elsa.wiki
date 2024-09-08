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

Pokud aktivní prodejce toto nastavení nemá, upozorňuje Inspektor. 

Na aktivního prodejce, který neobjednal více nž 4 měsíce, upozorňuje kontrola inspektoru nazvaná "VO na odchodu".

## Generování mapy prodejen
Aktivní prodejce, který má zaškrtnutu možnost "Kamenná prodejna", musí mít v RayNetu jednu nebo více adres prodejny. Název adresy prodejny vždy musí začínat výrazem "Prodejna". Za mezerou je pak název prodejny tak, jak bude zobrazen na mapě:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/a49186ad-8cbd-49a4-b892-57b74de8d575)

Adresa musí mít vyplněnu ulici, město, GPS souřadnice + alespoň jedna adresa VO musí mít vyplněno WWW.

Pravidelný noční job sestavuje mapu prodejen -> následující den by se měly provedené změny projevit na [mapě](https://www.biorythme.cz/prodejny)

Adres prodejen může být k jednomu prodejci zadáno i více než jedna, název každé z nich musí začínat řetězcem "Prodejna " a dále pokračovat jedinečným názvem (např. "Prodejna naBoso Dejvice", "Prodejna naBoso Brno", "Prodejna naBoso Zlín")

Kvůli chybě v systému RayNet je třeba často GPs souřadnice zadávat ručně. Získat je lze např. z map Google - po nalezení prodejny kliknout pravým tlačítkem na marker:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/7eef1978-29ec-4b28-9f67-9e5fdac77a1d)
 

