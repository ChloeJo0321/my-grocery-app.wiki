### 1. Optimistic Update vs. Pessimistic Update



## 2. useRef vs. useState

- How to update total price
```js
setTotal((total) => total + itemTotal);
```
Functional state updates in React allow you to update a component's state by passing a function to the state setter (e.g., setCount(prev => prev + 1)), rather than a direct value.

Reference: https://react.dev/learn/updating-objects-in-state



## 3. `<button onClick={function}> vs. <button onClick={() => function(param)}>`
To prevent unnecessary re-rendering and make the function execute only when clicked, use () =>
