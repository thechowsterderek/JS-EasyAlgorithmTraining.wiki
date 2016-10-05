# This is a showcase of what I learned through FreeCodeCamp Front End Development Course (Basic Algorithms)

This is only a small sample of the total basic algorithm section and what the code I used to solve them.

### Where do I belong ?
Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.

    function getIndexToIns(arr, num) {
       var i = 0;
        //sort the array in order
       arr.sort((a,b) => a-b);
       while (num > arr[i]) {//find the place where the second argument belongs
          i++;
       } return i;
    }

**Review by Me**

Difficulty: 0.5/5 *

My thoughts

Pretty basic alg practice, I sorted the array first before looping through it. Find the index where the integer belongs

Test String

([5, 3, 20, 3], 5) // returns 2


### Destroyer

You will be provided with an initial array (the first argument in the destroyer function), followed by one or more arguments. Remove all elements from the initial array that are of the same value as these arguments.

    function destroyer(arr) {
      //gets arguments outside of the array given
      var args = Array.from(arguments).slice(1);
      return arr.filter(function(val) {
        //delete according to the value uses closures
        return !args.includes(val);
      });
    }

**Review by Me**

Difficulty: 1/5 *

My thoughts
I used the filter function to find out which values are in the args and in the array and remove it


Test String

([1, 2, 3, 1, 2, 3], 2, 3) // returns [1,1]

### Caesar Ciphering

One of the simplest and most widely known ciphers, return a string shifted 13 places

    function rot13(str) {
    //regex exp to get all letters and ignore caps

    return str.replace( /[A-Z]/gi , function(c) {
        if (c <= "M") {
    //using charcode to shift space according to letter
        return String.fromCharCode(c.charCodeAt(0) + 13);} 
        else {
    return String.fromCharCode(c.charCodeAt(0) - 13);
            }
        });
    }

**Review by Me**

Difficulty: 1.5/5 *

My thoughts
Coding the basic translations weren't that hard. I used the replace method with a function as a perameter to replace each letter where they belong after the translation.


Some Test ciphers

GUVF VF ZL FRPERG ZRFFNTR //This is my secret message

SERR CVMMN!//Free Pizza!


