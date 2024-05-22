# Přidávání náhledu produktů do blogu

1. Připravit stránku s požadovaným výběrem produktů (https://www.biorythme.cz/e-shop/kremy-vyber-do-blogu)
![image](https://github.com/MichalTecl/Elsa/assets/10805704/54ef0076-77bb-48f9-80a6-ec49fd66b020)

2. Tato stránka musí obsahovat HTML blok s tímto kódem:
```html
<script src="/files/mt/productpreviewstrip.js" data-privacy-group="regular"></script>
```

3. V blogovém příspěvku přepnout na zobrazení "HTML":
![image](https://github.com/MichalTecl/Elsa/assets/10805704/7be69279-7ffc-49ec-b12f-df19647c9baa)

V HTML na požadované místo vložit tento kód pro zobrazení výběru:

```html
<div class="productPreviewStripFrameContainer">
  <iframe class="productPreviewStripFrame" src="ZDE VLOŽIT URL NA STRÁNKU S NÁHLEDEM" data-privacy-group="regular"></iframe>
</div>
```


Tedy např:
![image](https://github.com/MichalTecl/Elsa/assets/10805704/3d53069d-5f3e-48cf-8717-5b880a25e25a)


