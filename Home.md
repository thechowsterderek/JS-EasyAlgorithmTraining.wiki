# Here I will use to showcase what I learned through FreeCodeCamp Front End Development Course

### Caesar Ciphering

One of the simplest and most widely known ciphers, return a string shifted 13 places

`function rot13(str) { // LBH QVQ VG!`
  `//regex exp to get all letters and ignore caps`
  `return str.replace( /[A-Z]/gi , function(c) {`
    `if (c <= "M") {`
      `//using charcode to shift space according to letter`
      `return String.fromCharCode(c.charCodeAt(0) + 13);`
    `} else {`
      `return String.fromCharCode(c.charCodeAt(0) - 13);`
    `}`
  `});`
`}`