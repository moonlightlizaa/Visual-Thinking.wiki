# Bouwen

Ik had nog nooit een content filter gemaakt en wist eerst ook niet waar ik moest beginnen dus ik had eerst op het internet gekeken hoe je het kan doen. Maar ik begreep de meeste manieren niet, of ze waren met een JavaScript library/framework gemaakt waar ik eigenlijk helemaal niets vanaf weet. 

Dus heb ik maar een manier bedacht waar ik zelf wel mee bekend ben en zou begrijpen. Het is misschien niet een ideale manier om een content filter te maken, omdat het best veel werk was. Maar dit was voor mij (met de kennis die ik tot nu toe heb) op dit moment de beste oplossing. 

## Code Preview

![code-screen](https://user-images.githubusercontent.com/106411511/211676796-f1519e82-3a8c-4914-83c1-c461326a9970.png)

## Uitleg Code

Ik ga nu in stappen beschrijven wat ik heb gedaan om mijn eindresultaat te bereiken. 

Stap 1: Als eerste heb ik in mijn HTML een paar dingen toegevoegd. Ik heb ID's aangemaakt voor mijn buttons. Ook heb ik een nieuwe section aangemaakt met de content van de bijhorende categorie. In dit voorbeeld is het de categorie van "Onderzoeken en Begrijpen". Ik heb het eigenlijk gewoon gekopieerd uit de eerdere code die er was en de naam van de class veranderd (simpelweg het woord filter voor alles toegevoegd), omdat ik aanpassingen moest maken in mijn CSS voor de grid.

Stap 2: Tijd voor CSS aanpassingen. Ik heb alle filter content even opnieuw in de grid moeten zetten, zodat ze wel naast elkaar te zien zijn. Vervolgens heb ik ook ervoor gezorgd dat de afbeelding weer de juiste grootte was. En uiteindelijk heb ik de display van `#filter-onderzoeken-begrijpen` op `none` gezet, zodat het niet zichtbaar is. De bedoeling is om dit later zichtbaar te maken met JavaScript. 

Nu komt het spannende gedeelte! JavaScript!

Stap 1: Ik heb als eerste met `let` alles gedeclareerd. Ik had voor de namen gekozen voor iets dat logisch was, zodat ik later wel nog wist wat het was. Deze zijn ook belangrijk voor de uitleg maar ik was vergeten om ze in de screenshot te zetten. 

`let mainContent = document.getElementById("mainContent");`
`let moreContent = document.getElementById("loadMore");`

Stap 2: Ik heb een function met de naam `filterOnderzoekenBegrijpen` aangemaakt met daarin een if/else statement. Ik had deze zomer een korte javascript zelfstudie cursus gedaan waarin ik had geleerd over if/else statements, dus ik wist al ongeveer hoe ze werkte. 

Simpel uitgelegd: Als de display van `filterOnderzoek` gelijk is aan `none` dan is de display van `mainContent` en `moreContent` `grid`. en Als `filterOnderzoek` gelijk is aan `grid` dan is de display van  `mainContent` en `moreContent` `none`. (Dit is hoe ik het het best in mijn eigen woorden kan uitleggen). 

Stap 3: Ik moest er natuurlijk wel voor zorgen dat de display van `filterOnderzoek` naar `grid` zou veranderen en daarvoor heb ik een nieuwe function gemaakt (ik had eerst nog geprobeerd om het in dezelfde function te zetten als de if/else statement, maar mijn code werkte toen niet, oops.) die ik `showFilterOnderzoeken` heb genoemd. Daarin heb ik met `style.display` de display veranderd naar `grid`.

Dit word allemaal getriggered als je op de button klikt. Hiervoor heb ik een event listener toegevoegd voor de button. 
En omdat er een if/else statement is, verdwijnen de `mainContent` en `moreContent` wanneer de display veranderd naar `grid`.

Stap 4: Ik heb dit eigenlijk gedaan voor elke categorie, dus het herhaalt zich steeds. Maar ik kwam erachter dat als je van de ene categorie naar de ander gaat je de oude er nog bij ziet. Dus moest ik bij elke categorie ook nog even in de function erbij zetten dat de display van de andere categorieën naar `none` gaan anders zijn ze nog zichtbaar als je wisselt van filter.





