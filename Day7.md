#Javascript Review

https://github.com/WangYuTong2005/newSite/wiki/Day6

1. Javascript only works in a browser within the `[script]`

2. Javascript is the programming lamguage for the web

3. List of data types

```
name = "X"; //This is a string variable
age = "11"; //This is a string also

myage = 11; //This is an integer, whole number (include negative number)
pi = 3.14；//This is a float fractional number (include negative number)

isOld = false; //Boolen data type

cars = ['BMW', 'Ford', 'GMC']; // Collection data type is called an array
alert(cars[0]); //This will return 'BWM'
```
Day 7

1. Learned how to test conditions and change the flow of your program (normally programs run sequential)
   - you can have as many else if statements required
   ```
   x = 5;
   if (x > 0) {
      console.log("greater");
   } else if (x < 0) {
      console.log("lesser");
   } else {
      console.log("0");
   }
   ```

2. Math in Javascript follows order of operations (BEDMAS - Brackets, Exponents, Division, Multiplication, Addision, Subtraction)

3. Common math and comparision operations
   - >, <, = (Assign a value to variable), == (Test equality), ! = (Not equal), * = (Multiply), / = (Division)

4. Inputbox & Submit
   1. bodypart 
      ```
      <button class="inputbox" onclick="myfunction()">submit</button>
      <input class="inputbox" id="myinput">
      ``` 
   2. scriptpart
      ```
      function myfunction() {
          myinput = document.getElementById("myinput");
          alert(myinput.value);
          myinput.value = "";
      }    
      ```
   3. CSSpart
      ```  
      .inputbox {
        padding: 20px;
        color:black;
        background-color: #9bf6ff;
        float:right;
      }
      ``` 