Cheat sheet for skill demos.

**Frontend** Create a new React component and render it

```
  //You would render this in another component with <HelloWorld />
  function HelloWorld(){
    return <>
      <p>Hello World</p>
    <>
  }
```

**Frontend** Make a component that takes props.  Render it twice with different props.

```
  //To render this, write something like:
  //  <HelloPerson name="Bob"/> or <HelloPerson name="Alice"/>
  function HelloPerson(props){
    return <>
      <p>Hello: {props.name}</p>
    <>
  }
```

**Frontend** Make a "stateful" component

```
  //Put this up with your imports
  import * as React from "react"

  //Put this down near your other components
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


