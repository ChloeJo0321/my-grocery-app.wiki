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
- e.g.  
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
<img width="600" height="550" alt="image" src="https://github.com/user-attachments/assets/438c0add-b7e2-4041-a653-f259aa5ca3ae" />

