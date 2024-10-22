# 1. User Experience

## Doelgroep & Randvoorwaarden

**Beschrijf de verschillende type personen in jouw doelgroep en bepaal wat de randvoorwaarden zijn die door bijvoorbeeld hun devices of tech-geletterdheid gesteld worden:**

De doelgroep zijn buurtbewoners uit Amsterdam en omgeving die geïnteresseerd zijn in samen groener leven. Dit betreft alle leeftijden, maar met name ouderen. Ook is het een hele multiculturele doelgroep van mensen met verschillende achtergronden.

**De randvoorwaarden voor deze doelgroep zijn:**
- Eenvoudige en duidelijke interface
- Toegankelijkheid
- Responsive design
- Hoog genoeg contrast
- Minimaal lettertype van 16px en als toevoeging een optie om de letters groter te maken
- Meertalige ondersteuning
- Eenvoudige taal

### Conclusie:

Het platform moet eenvoudig te gebruiken zijn, vooral voor ouderen en mensen met beperkte technische kennis. Tegelijkertijd moet het aantrekkelijk en functioneel zijn voor jongere/technisch vaardigere gebruikers. Meertalige ondersteuning, toegankelijkheid en een gebruiksvriendelijke interface zijn essentieel om alle buurtbewoners bij een gezamenlijk groenere leefstijl betrekken en niemand buiten te sluiten.

## WCAG Audit tech-stack

**Onderzoek jouw tech-stack op user experience. Bijvoorbeeld door het doen van een snelle WCAG audit met lighthouse of Axe of een device test met een van de devices uit het device lab (de plastic koffers). Houdt je eerdere ervaring bij FDND met betrekking tot UX in het achterhoofd:**


### Performance

Ik heb de performance van de stekjes pagina getest en die kwam uit op 100%!:

<img width=400 src="https://github.com/user-attachments/assets/1e7b8ba5-c92b-4ca4-9739-ab4a3beaef48">

Vervolgens heb ik de performance van de stekjes detailpagina getest en die kwam uit op 82%:

<img width=400 src="https://github.com/user-attachments/assets/8ea1f7de-8412-42f9-83b6-b8e6ceabdf97">

Dit komt omdat de de foto die als header gebruikt wordt erg groot is.
Wellicht dat je net zoals met Directus, met Hygraph ook de foto's naar beter format zoals AVIF of WEBP kan converteren.

#### Bron
- [Image SEO with headless CMS](https://hygraph.com/blog/image-seo-with-headless-cms)

### Accessibility

- **De stekjes pagina:**

![image](https://github.com/user-attachments/assets/a201c8ca-a717-45e4-a755-8387b7b5ba7d)

![image](https://github.com/user-attachments/assets/b59cb76e-5d48-467e-a68b-483b3fc63f4d)

Dit is makkelijk op te lossen door de overbodige alt tekst weg te halen en de alt leeg te laten.

- **De stekjes detailpagina:**

![image](https://github.com/user-attachments/assets/7f47e601-3690-4d98-aecd-84ccda1d9407)

### Responsiveness

- **De stekjes pagina:**

<img width=250 src="https://github.com/user-attachments/assets/2f70e431-69ce-4b10-86ff-c8a8819d83c7">
<img width=350 src="https://github.com/user-attachments/assets/4eea79b7-f4a8-4153-808c-2e6c39841e50">
<img width=600 src="https://github.com/user-attachments/assets/9e537180-a0ad-4da6-b413-170d3d24f405">

- **De stekjes detailpagina:**

<img width=250 src="https://github.com/user-attachments/assets/74344320-592f-4eed-8a73-ad4e5b37fba1">
<img width=350 src="https://github.com/user-attachments/assets/a18d6052-d5e3-4d62-b216-ab96249e838d">
<img width=600 src="https://github.com/user-attachments/assets/daa87af8-6178-49e3-9c4f-eecd495ded8d">


### Keyboard 

Alles op de website is tabbaar, de stekjes hebben alleen geen focus state wanneer je erop tabbed. Dit zou nog verbeterd kunnen worden.