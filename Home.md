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
function Component() { <br/>
  // 1️⃣ state <br/>
  const [data, setData] = useState(); <br/>

  // 2️⃣ function <br/>
  const fetchData = () => {}; <br/>

  // 3️⃣ useEffect <br/>
  useEffect(() => { <br/>
    fetchData(); <br/>
  }, []); <br/>

  // 4️⃣ return <br/>
  return <div />; <br/>
} 