## 1337 Force arbetsrutiner
Här beskriver vi kort hur vi jobbar med främst github, men eventuellt även annat.

### Github
- [Kort förklaring av gits struktur](https://www.youtube.com/watch?v=OqmSzXDrJBk)
- [Användbar tutorial för att använda git med cmd](https://www.youtube.com/watch?v=HVsySz-h9r4)
- När man skall göra ändringar i koden som kan påverka delar som andra arbetar med bör man göra det i en separat branch.
- Med jämna mellanrum (minst dagligen) bör man commita, glöm inte att också pusha.
- När en ny sida eller funktion är färdig (eller man rättat ett fel) så skall branchen mergas med mastern genom en pull request.
- Efter en merge kan branchen raderas om man inte direkt skall fortsätta arbeta i den, man kan skapa en ny branch med samma namn senare.
  - Observera att när en branch raderas på GitHub, så kan den fortfarande finnas kvar hos användare som pullat ner den på sina maskiner. Då måste man själv radera branchen lokalt för att bli av med den.
- Nya förslag och upptäckta fel som man inte kan börja arbeta med direkt kan sparas som issues på GitHub, så att alla kan läsa och arbeta med dem om de har tid. När man rättat ett fel så stänger man issuet.


### Övrigt
- Det finns en reset-fil under css-mappen. Denna fil måste inkluderas i alla html-filer för att kunna fungera. För att lägga till skriv in ex `<link rel="stylesheet" type="text/css" href="reset_css.css">` under `<head>` - taggen.

## Erfarenheter
NIL
