1 . What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll  ???
ANS >>>



getElementById takes an element with a specific id. It always returns a single element, because id is unique.
getElementsByClassName can take multiple elements with a specific class name. It returns multiple elements at once.
querySelector uses a CSS selector to return the first element that matches. It can search by id, class, or tag.
querySelectorAll uses a CSS selector to return all elements that match.


 2. How do you create and insert a new element into the DOM ???

ANS >>>




To create a new element, `document.createElement()` is used. Then its content or attributes can be set. Finally, it is inserted into the parent element using `appendChild()` or another DOM method.

3. 3. What is Event Bubbling? And how does it work?
ANS >>



Event Bubbling is a DOM event propagation method where, when an event occurs on an element, that event first occurs on the target element and then gradually travels up to the parent elements.

4. What is Event Delegation in JavaScript? Why is it useful?
ANS>>




Event Delegation is a technique where an event listener is placed on a parent element, so that events of its child elements can be handled. There is no need to place a separate listener on the child element.

It is used because:

. It reduces the hassle of placing separate listeners when there are many child elements.

. New dynamically added elements can also be handled through the parent listener.

. It saves memory and performance.


5. What is the difference between preventDefault() and stopPropagation() methods?
ANS>>





preventDefault() and stopPropagation() are two methods that have different uses:

preventDefault(): Stops the default behavior of an event.

For example, to prevent page reloads or navigation when a form is submitted or a link is clicked.

stopPropagation(): Stops event bubbling or capturing. That is, the event will not reach the parent element.

