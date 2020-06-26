1. Quiz 
   1. Objects are a data type enclosed in the following characters.
      ```
      { }
      ```
   Should be 100%, but click wrong :(

2. Big Data
   1. https://github.com/fanzeyi/pokemon.json/blob/master/pokedex.json
   2. https://github.com/Thomasevano/eminem_quotes.github.io/blob/af4fcd338763601d9f4a29799e2026f03c2d2b40/api/quotes.json
   3. Incorporate full pokedex to linear search

3. Push data to page
   1. https://www.w3schools.com/jsref/prop_html_innerhtml.asp
   2. ```
      <script src="eminem.json"></script>
      data = BEFORE JSON FILE !!!
      for (i=0;i<data.length;i++) {
                if (data[i]['song_name'].toLowerCase() == myinput.value.toLowerCase()) {
                    //alert(data[i]['album_name']);
                    //alert(data[i]['link'])
                    //alert(data[i]['cover'])
                    //alert(data[i]['author'])
                    mydiv.innerHTML = "<h1>" +data[i]['album_name']+ data[i]['link']+ "</h1>"
                    
                    break;
                }
            }
            
            myinput.value = "";
        }  
      ```

    