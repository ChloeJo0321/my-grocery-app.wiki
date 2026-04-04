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
```

