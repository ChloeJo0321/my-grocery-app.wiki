The below is what I learned from this project.

## Add to Cart Button
### 1. useEffect(): 
1) Always placed top in the function component
2) There is an order among multiple useEffect hooks


### 2. Changing button text using ternary Operator (JS)
{ isData === true
? "Already in Cart"
: isData === false
? "Added to Cart"
: "Add to Cart" }

### 3. Git commit
- git pull
- git add .
- git commit -m "text"
- git push

### 4. How to write a React Component
function Component() {  
  // 1️⃣ state  
  const [data, setData] = useState();

  // 2️⃣ function  
  const fetchData = () => {};  

  // 3️⃣ useEffect  
  useEffect(() => {  
    fetchData();  
  }, []);  

  // 4️⃣ return  
  `return <div />`;  
}

### 5. Event handler function to handle change in product quantity  
e.g.  
```js
const handleChange = (event) => {  
setQuantity(event.target.value);
};
function ChangeQuantity() {
    const handleChange = (event) => {
      setQuantity(event.target.value);
    };
    return (
      <>
        <div className='quantity-container'>
          <span>Quantity: </span>
          <select value={quantity} onChange={handleChange}>
            <option>1</option>
            <option>2</option>
            <option>3</option>
            <option>4</option>
            <option>5</option>
          </select>
        </div>
      </>
    );
  }  
```
- Event props used in React e.g. onChange
| Event Prop | Trigger Condition | Example |
|------------|-----------------|--------|
| `onClick` | When an element is clicked | Button click |
| `onChange` | When a value changes | `<input>`/`<select>` value change |
| `onSubmit` | When a form is submitted | `<form>` submission |
| `onFocus` | When an element gains focus | Clicking into an input field |
| `onBlur` | When an element loses focus | Leaving an input field |
| `onKeyDown` | When a keyboard key is pressed | Enter, Esc, etc. |
| `onKeyUp` | When a keyboard key is released | Checking typed text |
| `onMouseEnter` | When the mouse pointer enters an element | Hover effect start |
| `onMouseLeave` | When the mouse pointer leaves an element | Hover effect end |
| `onDoubleClick` | When an element is double-clicked | Image zoom, etc. |
| `onDrag` / `onDrop` | When dragging starts / ends | File upload |
| `onInput` | When the input value changes (`input` event) | Real-time input handling |
