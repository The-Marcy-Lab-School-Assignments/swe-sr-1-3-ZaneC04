# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

`findIndex`and `indexOf` hold many similarities, but also hold some key differences. Both are array methods that return an index, but each method has different parameters and differ in **what** index they return. 

#### findIndex
The official definition of findIndex [from MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex) is "returns the index of the first element in an array that satisfies the provided testing function". To put it in simpler terms, findIndex will **return the first index that passes the test that is inputted**. Here is an example.
```js
const nums = [1, 8, 3, 7, 9]

// syntax: array.findIndex(callbackFunction, otherArguments) 
const evenNumIndex = nums.findIndex((num) => num % 2 === 0)

console.log(evenNumIndex) // output: 1 
```
In this example, we are invoking `findIndex` on our array `nums` in order to find the index of the number that is even. To do this, our callback function in `findIndex` iterates through each number in the array (called `nums`) and test if that number, when divided by 2, has a remainder of zero. If it does, then will return the index of that number. As shown, findIndex is useful for **testing sets of data** and **outputting the index of the first peice of data that passes said test**. Another example to use `findIndex` could be for automatically testing large arrays of data and wanting a singular output.

#### indexOf
Similar to `findIndex`, `indexOf` also returns an index number but with some differences. According to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf), `indexOf`"returns the first index at which a given element can be found in the array". To rephrase, we are inputting a peice of data and **searching for the index that has that peice of data**. Here is an example that shows this. 

```js
const fruits = ['apple', 'banana', 'orange', 'watermelon']

// syntax: array.indexOf(searchValue, indexToStartSearchingFrom)
const bananaIndex = fruits.indexOf('banana')

console.log(bananaIndex) // output: 1

```
As shown above, we are using `indexOf` to find the index of `'banana'` in the `fruits` array. This is done by `indexOf` iterating through each element in the array, then checking to see it matches the string of `banana`. We are **not** testing each array with an expression, but **searching for a matching element**. Another way to think about this would be that `indexOf` tries to find a match of the data you put in, and will then tell you where the match for your pair is. This can be useful for large arrays aswell, but instead of automating the process of tests, `indexOf` is used to look for a specific peice of data you might need but can't find yourself. 