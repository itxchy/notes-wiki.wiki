# Functional Functions

### `.map`  
  
The `.map` method iterates through an array or an object, and returns the result to a new array or object.  

```javascript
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
// Add the previous value and current value together.

var array = [4,5,6,7,8];
var singleVal = 0;
// Only change code below this line.

  singleVal = array.reduce(function(previousVal, currentVal) {
    
    return previousVal + currentVal;
    
  });
```
> singleVal = 30
  
### `.filter`  
  
Filter checks each item in an array against a "truth test". The items that pass get returned to the new array.

```javascript
// Only return values that are 5 or less.

var array = [1,2,3,4,5,6,7,8,9,10];
  // Only change code below this line.

  newArray = array.filter(function(val) {
    
    return val <= 5;
    
  });
```
> newArray = [1,2,3,4,5]




