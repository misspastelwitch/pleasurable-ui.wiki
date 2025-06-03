Hier ga ik testen hoe snel de data word ingeladen met de PageSpeed Insights. Dit ga ik doen met Desktop en Mobile.

## Mobile

![image](https://github.com/user-attachments/assets/b47f33cc-fcc8-4464-92f5-bd7f68d90206)

Voor de mobile zijn er nog wat problemen met de LCP, de grootte van de afbeeldingen nemen veel tijd in beslag voor de webpagina om te laden. Aangezien deze uit de API komen is het niet mogelijk om dit zelf op te lossen dit moet door zelf een AVIF en WEBP van het bestand te hebben maar dan valt heel het idee van server-side weg.

Ook is er te veel onnodige CSS dit komt omdat er twee CSS stylesheets zijn en dat er classes sowieso elkaar overlappen.

## Desktop

![image](https://github.com/user-attachments/assets/6ffc49df-2e26-4cff-905e-e22d212b4667)

De website is wat desktop vriendelijker, echter kunnen de afbeeldingen om dezelfde reden als mobile kleiner in de API opgeslagen worden. Verder is er niet veel verschil met de mobile version.