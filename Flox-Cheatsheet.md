# Přidávání náhledu produktů do blogu

**1. v textovém editoru (Word...) si připravit značku**, která začíná \<p class="productStripSource" style="display: none;"\> a končí \</p\>, obsahem jsou 3 url na stránky produktu na e-shopu oddělené odřádkováním nebo např. mezerou. Příklad:

```html
<p class="productStripSource" style="display: none;">	
  /p/209/sleva-15-namixuj-si-svou-sadu-kosmetiky
  /p/186/balzam-n-arty-s-chia-olejem-malina
  https://snap0330-ana.flox.cz/p/184/balzam-na-rty-s-chia-olejem-meloun
</p>
```
> [!TIP]
> Adresy mohou být uvedeny bez serveru, tj. např.: /p/209/sleva-15-namixuj-si-svou-sadu-kosmetiky ale i celé https://snap0330-ana.flox.cz/p/184/balzam-na-rty-s-chia-olejem-meloun
> Nevýhoda používání celých adres je, že náhledy nebudou funkční po přenesení na stínovou kopii, případně pokud se někde něco zobrazuje ve formě "ana.flox.cz" místo "biorythme.cz"

**2. V editoru blogového příspěvku připravit na požadovaném místě **odřádkování****:
(Je důležité, aby námi vkládaná značka nebyl vnořena do jiných HTML značek používaných sytémem Flox)

![image](https://github.com/MichalTecl/Elsa/assets/10805704/dcd5b90b-241a-46bc-8daf-c1654eb228d4)


Přepnout do HTML režimu:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/e5010312-b29b-4b0e-8c42-3b5008271146)

a vyhledat na předpokládaném místě odřádkování (tj. prázný odstavec \<p\>\</p\>):

![image](https://github.com/MichalTecl/Elsa/assets/10805704/43944b6a-3392-4a7e-b846-8da341343649)

Prázdný odstavec v HTML nahradit připravenou značkou:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/82122b76-94c1-4030-8c81-08dcdde600fb)


**3. Příspěvek uložit a zkontrolovat**, že se náhledy správně zobrazují v článku:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/66bc62d4-332e-4b71-9822-7bf68117f5ca)



***
Náhledy vygenerované z defaultního obsahu stránek s produkty často nevyhovují, např. kvůli dlouhému popisku atd. Pro potřeby náhledů je možné vytvořit **alternativní data produktu**:

1. V textovém editoru (Word...) si připravíme značku, která začíná _\<p class="blogProductDataSet" style="display: none;"\>{_ a končí _}\</p\>_. Obsahem pak jsou dvojice typu "klíč":"hodnota"***,***

```html
<p class="blogProductDataSet" style="display: none;">
{		
    "productTitle":"Alternativní nadpis produktu",
    "productDescription":"Alternativní popisek produktu",
    "imageUrl":"alternativni/url/obrazku"
}			
</p>
```
Klíče jsou fixní productTitle, productDescription, imageUrl. Hodnotou může být cokoliv. Je nutné dodržet formát, tedy uzavření do složených závorek, uvozovky, dvojtečky, čárky... Pokud by v hodnotě musely bát uvozovky, je třeba před ně vložit zpětné lomítko. Př::

```html
<p class="blogProductDataSet" style="display: none;">
{	
    "productDescription":"popisek, kde je něco \"v uvozovkách\", které ale díky zpětnému lomítku nejsou považovány za speciální znak"
}			
</p>
```

2. Otevřeme Dlouhý popis produktu v HTML:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/9d4b0851-18b3-407a-9560-cd566465899a)
 
a na úplný konec vložíme připravenou značku:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/1c2cbb7c-8cbb-4b64-a6fd-5058f912581b)

3. Zkontrolujeme, že se v blogovém článku produkt zobrazuje s alternativními daty:

![image](https://github.com/MichalTecl/Elsa/assets/10805704/7ee69a6c-e735-49f1-9310-832583813743)

[demo](https://snap0330-ana.flox.cz/n/jak-jsme-pridali-nahledy-produktu)

# Vložení formuláře pro sběr e-mailů do těla textu blogu

V HTML režimu editace článku na příslušné místo vložit značku:
```html
<p class="mailCollectForm" style="display:none; min-height:361px"></p>
```

# Customizace titulku výpisu produktů

Administrace -> Stránky -> Rozkliknout stránku s produkty -> Kliknutím a název otevřít blok "Zobrazit vybrané produkty" nebo "Zobrazit vybrané kategorie" -> Přejít na záložku "Nastavení bloku" -> Požadovaný text vyplnit do kolonky "Nadpis":

![image](https://github.com/user-attachments/assets/16d1494f-c15b-425c-b439-8aa38189277e)

# Definice sad pro vybírání produktů na webu

Administrace -> Produkty -> Otevřít požadovanou sadu, na konec HTML popisku vložit tag s definicí sady:
![image](https://github.com/user-attachments/assets/469ca8fd-e631-4b6c-b9b8-ff34e3e11271)

```html
<p style="display: none;">
##SADA{ 
    "Mega deodorant (80 g v plastu)": [ "Citronová meduňka (bez sody)", "V cukrárně (bez sody)", "V lese najdeš se (bez sody)", "Citronová meduňka (se sodou)", "Růžová zahrada (se sodou)", "Levandulové pole (se sodou)", "Pačuli, máta, rozmarýn (se sodou)"], 
    "Mega pleťový krém (60 ml)": ["Citronová meduňka (mastná pleť)", "Arganový olej, levandule (smíšená, normální pleť)", "Anti-pupínek (akné, problematická pleť)", "Smyslná a věrná sama sobě (suchá, zralá pleť)", "Kakaové máslo, vanilka (suchá, citlivá pleť)", "Olej z granátového jablka (citlivá pleť)"] 
	}
</p>
```
```SQL
INSERT INTO KitSelectionGroupItem (ItemName, KitSelectionGroupId, Shortcut, InTextMarker)
SELECT TOP 1 N'Výhodné MEGA balení: bezsodá Citronová meduňka', ksg.Id, N'bezsodý Citronová meduňka', N'Citronová meduňka (bez sody)' 
  FROM KitDefinition kdef 
  JOIN KitSelectionGroup ksg ON (kdef.Id = ksg.KitDefinitionId)
  JOIN KitSelectionGroupItem ksgi ON (ksgi.KitSelectionGroupId = ksg.Id)
  WHERE kdef.ItemName = N'3 velké výrobky podle vlastního výběru s velkou slevou 20 %'
    AND ksg.Name = N'Mega Deo'
    AND NOT EXISTS(SELECT TOP 1 1 FROM KitSelectionGroupItem exi WHERE exi.InTextMarker = N'Citronová meduňka (bez sody)') 
```

# Ribbon

V administraci je trvale tento blok:

![image](https://github.com/user-attachments/assets/5af2bdf2-860e-401b-9ea6-032e4f911b18)

Aktivace a deaktivace ribbonu na stránkách se dělá očičkem v pravém rohu bloku. 

Změny obsahu možno provádět normálně v textovém editoru, v HTML režimu potom:

![image](https://github.com/user-attachments/assets/e7f36d2f-33c8-4a42-9853-3e1c2a1faab1)

Kliknutím na křížek návštěvník schová ribbon. Tento stav platí v konkrétním prohlížeči (tj. na mobilu nebo na počítači v práci uvidí ribbon znova) a pro konkrétní text ribbonu (tj. při příští akci s jiným textem bude zase ribbon viditelný pro všechny)
