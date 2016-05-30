string: `"a string"`

```js
var str = "some string"
str.length
str.substring(1,2) //o, index >= 1 , < 2
```

comment: `//some comment`

`confirm("some confirmation msg") //will show a confirmation dialog`

`prompt("some input needed") //will show a dialog to input some text`

`console.log("some log information") //log some msg into console`

```js
// if statement is same to c++
if (true) {
  console.log(true)
} else {
  console.log(false)
}
```

```js
// for statement is same to c++
for (var counter = 1; counter < 11; counter++) {
	console.log(counter);
}
```

```js
//while, same to c++
while(someCondition){
  dothimething
}
```

```js
// do while, use this for the case that you want the loop run at least once
do {
  do something
} while (condition)
```

```js
// function define
var functionName = function(param1, param2) {
  // do something
  return 0
};
// call function
var result = functionName(param1, param2);
```

```js
// scope of var
var outerVar = 1
var aFunction = function(){
  outerVar //1
  var outerVar = 2
  outerVar = 3 //inner scope value of 2
}
outerVar //value of 1
```