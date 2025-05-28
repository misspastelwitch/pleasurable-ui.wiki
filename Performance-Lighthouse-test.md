Hierbij heb ik de mobile en performance gebruikt omdat dit het apparaat is wat soms moeilijk Rendert (door slechte verbinding).

## Publicatie Hoofdpagina

![image](https://github.com/user-attachments/assets/f17c1487-e82e-40f2-8e1b-9c8301ae62e7)

Het blijkt uit het rapport dat de performance nogal achter ligt, dit komt door First Contentful Paint en Large Contentful Paint. Het blijkt dat vooral de foto's die worden opgehaald uit de database een grote viewport hebben. Hierbij is het belangrijk om AVIF of WEBP images te gebruiken. Dus de image tags moeten worden veranderd naar picture tag.

## Vacaturepagina

<img width="856" alt="image" src="https://github.com/user-attachments/assets/101c58a2-434b-47dd-9f4f-e5fcedaec6bb" />

Hier zijn minder punten die veranderd moeten worden aangezien er weinig images in de file staan. Wel is er een LCP probleem met de intro text maar aan de text zelf kan je niets veranderen. Er kan ook wat minder unused CSS gebruikt worden maar dit komt door de twee stylesheets waar wij in werken.