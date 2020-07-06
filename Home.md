# Welcome to the countdown wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title></title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html for this web app just contains two textboxes and a button to get the event name and event date. These values will be used to calculate how many days til the event or how many days have passed.


## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`return`]()
[`indexOf`](https://www.w3schools.com/jsref/jsref_indexof.asp)
[`new Date()`](https://www.w3schools.com/js/js_dates.asp)
[`getTime()`]()
[`Math.ceil()`]()
[`towLowerCase()`]()
[`toDateString()`]()
[`substring()`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase()`]()
[`concat()`]()
***

The Javascript for this web application contains a $ function that is used to the element object.

The calculateDays() function is the event handler for the onclick event used to calculate the days til the event. It starts off by getting the values for the event and date and storing them in variables. Then, the text node for the <p> element with message as its id is stored in another variable.
Before any calculations can be done, the data needs to be validated first. So, the next function checks to make sure that event and dt values are not empty by using the length value of the string object. If the length is equal to 0 then a message is displayed to the user using the nodeValue of the msg object. Each if statement has a `return` after the msg, this is so the function ends, otherwise the function will keep running and the messages will get overwritten by the last.

The next check will be for the date variable. Here, the `indexOf method` is used to check for a slash. If the value is not found, indexOf will return -1 and a message is displayed similar to the first check.

Next, the year needs to be checked so that it matches the format of MM/DD/YYYY. To get the last 4 digits of the date, the `substring(start, end) method` is used to extract the characters between the starting value and ending value. In this case the starting value is the length of the dt.string - 4 which will result in the last 4 characters being extracted. Then the year variable is checked by the isNaN method to check if it is a number.

The last check will convert the event date into a date object so the calculations can be done.

