# How will you add an element at the END of an array ?

**Answer :**
 
> ❌ Array.push() vs ✅ Array.concat(newElement)

***

**Syntax :**

> ❌ Array.push() vs ✅ Array.concat(newElement)

***

**Example :**

> ✅ Using Array.concat() > mutates original array > NO

```javascript	
	let arr = [1, 2, 3];
	let newArr = arr.concat(4);  	// returns a new array
	console.log(newArr);  		// Output: [1, 2, 3, 4]
```

> ❌ Using Array.push() > mutates original array > YES
```javascript
 		let arr = [1, 2, 3];
 		arr.push(4);  		// modifies the original array
		console.log(arr);  	// Output: [1, 2, 3, 4]

```

**Edge cases if any :**
 
> Nope

**Detailed Explanation :**
 
> Nope

**For further reading:**
 
> Nope
