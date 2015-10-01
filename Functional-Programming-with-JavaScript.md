# Functional Functions

### `.map`  
  
The `.map` method iterates through an array or an object, and returns the result to a new array or object.  

```javascript
// Waypoint from Free Code Camp
// Add 3 to each number in the array

var array = [1,2,3,4,5];
  
newArray = array.map(function(number) {
    return number + 3;
  });
```
> newArray = [4,5,6,7,8]
  
### `.reduce`  

Reduce is useful for reducing an array into one value.

```javascript
var array = [4,5,6,7,8];
var singleVal = 0;
// Only change code below this line.

  singleVal = array.reduce(function(previousVal, currentVal) {
    
    return previousVal + currentVal;
    
  });
```
> singleVal = 30




