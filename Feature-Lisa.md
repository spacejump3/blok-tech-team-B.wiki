# Inloggen & profiel updaten🐰
Mijn feature in dit project was voornamelijk het inloggen. Het inloggen is van belang, omdat iedere gebruiker een eigen pagina nodig heeft waar hij/zij al zijn persoonlijke dingen doet, zoals het posten van zijn/haar dier, het liken en het opslaan van gevonden huisdiertjes. Bij het inloggen is het belangrijk om een sessie te creeeren, zodat de gebruiker niet de hele tijd opnieuw hoeft in te loggen voor elke route op onze website. Daarnaast is het belangrijk om iets van security te hebben, zodat hackers niet gemakkelijk binnen een account kunnen komen. Met deze aspecten heb ik rekening gehouden bij het bouwen van de inlogfunctie. 

Ook heb ik geprobeerd om mijn individuele gedeelte van project Tech te verwerken, dit was het updaten van profiel gegevens, zodat deze worden veranderd in het database, en je deze weer kan herbruiken. Als gebruiker zou je je naam, email of wachtwoord willen veranderen, op deze manier kan dit makkelijk geregeld zijn binnen de profiel pagina.

Als laatst heb ik nog een uitlogfunctie, zodat wanneer de gebruiker klaar is en wilt uitloggen de huidige sessie stopt en de gebruiker weer opnieuw zou moeten inloggen om op zijn pagina te komen.

## Huisstijl
Om te houden aan de juiste huisstijl hebben we de inlogpagina en registeerpagina hetzelfde gehouden, zodat ze beide goed passen met de rest van website. Hieronder is de login pagina te zien.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/112825800/229785545-a393ccb5-4bfc-46e2-896d-f9bd4c932805.png">
:--:
_inlog pagina_

## Database 🗳️
Bij de inlogfunctie heb ik ook binnen de collectie 'users' gewerkt. Nadat nieuwe gebruikers zich hebben geregistreerd, worden hun gegevens opgeslagen in de database. Hierna worden zij geleidt naar de login pagina, om nu proberen in te loggen met hun email en password. Alle geregistreerde password, worden gehasht en zo ook opgeslagen in de database. 

<img width="521" alt="image" src="https://user-images.githubusercontent.com/112825800/229809385-e37bd71a-779b-480e-b1b3-c13198f0635c.png">


In deze collectie is de user id, username, email en wachtwoord terug te vinden. Dit is van belang omdat het niet mogelijk is dat een user zich meerdere keren kan registreren. Daarnaast is het belangrijk om deze data op te slaan zodat de user zich later kan inloggen met deze gegevens.

## Inlog fout
Voor een gebruiker is het altijd fijn en handig om te weten wat er precies gebeurt of 

<img width="959" alt="image" src="https://user-images.githubusercontent.com/112825800/229804638-f5ac139a-19a4-4572-bb75-be05239f6de5.png">
:--:
_Error pagina_

## BYCRIPT
