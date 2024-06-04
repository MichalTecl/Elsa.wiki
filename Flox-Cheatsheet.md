# Přidávání náhledu produktů do blogu

1. v textovém editoru (Word...) si připravit značku, která začíná \<p class="productStripSource" style="display: none;"\> a končí \</p\>, obsahem jsou 3 url na stránky produktu na e-shopu oddělené odřádkováním nebo např. mezerou. Příklad:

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

2. V editoru blogového příspěvku přepnout na HTML zobrazení a připravenou značku vložit na místo, kde má být náhled zobrazen:
![image](https://github.com/MichalTecl/Elsa/assets/10805704/72070f1f-c313-4439-b236-7e30e9f24471)

> [!WARNING]
> Pozor


