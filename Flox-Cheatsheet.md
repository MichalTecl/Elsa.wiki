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



