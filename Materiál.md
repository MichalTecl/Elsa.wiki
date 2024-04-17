## Popis
Materiál je typ čehokoliv, co lze mít fyzicky ve skladu. Může to být surovina, směs, konečný produkt... Materiály se řadí do skupin (typ skladu):

## Typy skladu
* **Suroviny** - základní suroviny, které se na sklad dostávají nákupem
* **Hmoty** - produkty vzniklé výrobou ze surovin, vstupy k dalším krokům výroby
* **Výrobky** - koncové produkty vzniklé výrobou 

## Nastavení materiálů, editor
Vytváření a úpravy materiálů se provádí pomocí UI Sklady - Konfigurace - záložka dle typu skladu:
![image](https://github.com/MichalTecl/Elsa/assets/10805704/63134a70-eaee-447d-b09d-10c5682fb22d)

Každému materiálu lze nastavovat vlastnosti:

* **Název** unikátní název používaný v celém systému
* **Manipulační množství** typické množství a jednotka pro manipulaci s materiálem (g/kg má vliv na zobrazení v UI, důležité ale hlavně je, zda se používá hmotnost či ks...)
* **Automaticky spravovat šarže** pokud je aktivní, systém sám přiděluje čísla šarží a sám vybírá, z jaké šarže se odebere při spotřebě. Prakticky pro materiály, kde se šarže nesledují, např. obaly
* **Sledovat čísla faktur** - při zakládání šarže je povinné vyplnění č. faktury, na kterou byl materiál nakoupen
* **Sledovat nákupní cenu** - při zakládání šarže je povinné vyplnění ceny, za kterou byl materiál nakoupen
* **Sledovat výrobní cenu** - při zakládání šarže je povinné vyplnění výrobní ceny
* **Sledovat dodavatele** - při zakládání šarže je povinné vyplnění dodavatele, od kterého byl materiál nakoupen
* **Může být vyřízen v digitální podobě** - pro dárkové poukazy a pod., které fyzicky nemusí existovat
* **Unikátní čísla šarží** - aktuálně se nepoužívá
* **Varovat při minimálním množství** - systém varuje, pokud zásoba materiálu na skladě podkročí zadané množství (funkce Stav skladu TODO link)
* **Detekovat opuštěné šarže** - pokud je vyžadováno hlídání "opuštěných" šarží, lze nastavit každému materiálu podmínky této kontroly. Nastaví se počet dnů, po kterých je šarže považována za opuštěnou. Tento počet dnů může být od vytvoření šarže, nebo od posledního použití (použitím se myslí spotřeba při výrobě, prodej v e-shopu, alokace nebo navrácení do/z prodejní akce). Lze také přidat podmínku "Jen pokud byla použita novější šarže". V takovém případě se šarže nepovažuje za opuštěnou, pokud nebyly splněny všechny předchozí podmínky **a také** nebyla již použita novější šarže téhož materiálu.
 Po uplynutí nastaveného počtu dnů od požadované události může být zbývající množství šarže automaticky přesunuto do odpadu, nebo může být přidáno varování do [Inspektora](https://github.com/MichalTecl/Elsa/wiki/Inspektor) V takovém případě je třeba ještě vyplnit pole "Skupina upozornění". Pokud bude skupina upozornění např. "Opuštěné hmoty", vznikne v Inspektoru typ kontroly "Opuštěné hmoty". Tyty typy kontroly lze přiřadit různým uživatelům. Tato pravidla lze také spravovat hromadně pomocí [importu a exportu](https://github.com/MichalTecl/Elsa/wiki/Xls-Import-Export#pravidla-pro-opu%C5%A1t%C4%9Bn%C3%A9-%C5%A1ar%C5%BEe)
