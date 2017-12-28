### Skiss över superorderns flöde:
<img src="http://http://lerskall.se/onewebmedia/1337_force/Office%20Lens_20171219_155828_processed.jpg" width="650px">

### Hur den uppdaterade definitionen av `superOrder` och `drink` ser ut: 
Koden finns i `cv_script.js`.

function superOrder() {<br>
  this.drinks = [],<br>
  this.activeDrink = 0,<br>
  this.done = false,<br>
  this.orderTime = null,<br>
  this.finishTime = null<br>
};

function drink() {<br>
this.type = "",<br>
this.size = 0,<br>
this.ingredients = [0,0,0,0,0,0], *toping is always at pos '0', base at pos '5'* <br>
this.prize = 0,<br>
this.aborted = false,<br>
this.tempId = -1<br>
};