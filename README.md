# -practice-creating-arrays-2--Jessica---K-
Task 1.
let emptyArray = (7);
let filledArray = emptyArray.fill("Hello");
console.log(filledArray);
// Output: [ 'Hello', 'Hello', 'Hello', 'Hello', 'Hello', 'Hello', 'Hello' ]

Task 2.
let emptyArray = (7);
let filledArray = emptyArray.fill("Hello");
let arr = emptyArray.fill("Hey", 2, 5);
console.log(arr);

// Output: [ <2 empty items>, 'Hey', 'Hey', 'Hey', <2 empty items> ]

Task 3.
let numbers = Array(5);
for(let i = 0; i < numbers.length; i++) {
    numbers[i] = i * 10;
}
console.log(numbers);