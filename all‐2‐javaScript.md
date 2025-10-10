# How will you add an element at the END of an array ?

❌ Array.push() vs ✅ Array.concat(newElement)

```javascript
	✅ Using Array.concat() – Non-Mutable
		
		let arr = [1, 2, 3];
		let newArr = arr.concat(4);  	// returns a new array
		console.log(newArr);  		// Output: [1, 2, 3, 4]

        ❌ Array.push() mutates original array 

		let arr = [1, 2, 3];
		arr.push(4);  		// modifies the original array
		console.log(arr);  	// Output: [1, 2, 3, 4]
```

✅ Spread syntax (...) (ES6+)

var s = "JavaScript syntax highlighting";
alert(s);