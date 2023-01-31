Cheat sheet for skill demos.

**Frontend** Make a "stateful" component

```
  function ClickCounter(){
    let [count, setCount] = React.useState(0)

    return <>
      <p>The count is: {count}</p>
      <button onClick={()=>{
         setCount(count + 1)
      }}>Click Me!</button>
    <>
  }
```
