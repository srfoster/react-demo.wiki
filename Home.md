Cheat sheet for skill demos.

**Version Control** Getting your changes out to a github repo:

```
git add .
git commit -m "put your meaningful message here"
git push
```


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

**Frontend** Make a component that fetches JSON data from a remote API (e.g. weather.gov)

```
function WeatherForecast() {
  let [shortForecast, setShortForecast] = React.useState("No data yet")
  let [temp, setTemp] = React.useState("No data yet")

  React.useEffect(() => {
    fetch('https://api.weather.gov/gridpoints/SEW/114,68/forecast/hourly')
      .then((response) => response.json())
      .then((data) => {
        let firstPeriod = data.properties.periods[0]
        setShortForecast(firstPeriod.shortForecast)
        setTemp(firstPeriod.temperature)
      });
  })

  return <> 
    The forecast is: { shortForecast }
    <br/>
    The temperature is: { temp } degrees
  </>
}
```

Backend code to serve JSON (works on Glitch, try forking [this](https://glitch.com/~hello-express), will have to `npm install cors`):

```
const express = require('express')
const cors = require("cors") // importing the `cors` package
const app = express()
const port = 3000


app.use(cors()) // tells Express to use `cors`, and solves the issue

app.get('/', (req, res) => {
  res.send({"name": "Stephen", 
            "age": 20,
            "favoriteColors": [
                "red",
                "green",
                "magenta",
                "orange"
            ]})
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```

Sample JSON (for reference):

```
{
  "myPets": [
    {"name": "Bandit", "type":"cat", "status": "dead"},
    {"name": "Spices", "type":"cat", "status": "dead"}
  ]
}
```

Sample portfolio website that pulls JSON data from glitch:

```
import './App.css';
import * as React from 'react';

function App() {
  return (
    <>
      <Projects/> 
    </>
  );
}

function Projects(){
    let [data, setData] = React.useState(undefined)

    React.useEffect(() => {
      fetch('https://amplified-pretty-whippet.glitch.me/')
        .then((response) => response.json())
        .then((data) => {
          setData(data)
        });
    })

  return <> 
      
    <br/><br/>

    Projects <br/><br/> 

    {data && <Project project={data.projects[0]}/>}
    {data && <Project project={data.projects[1]}/>}
    {data && <Project project={data.projects[2]}/>}
  </>
}

function Project(props){
  return <div style={{border: "1px solid black"}}>
    Name: {props.project.name}
    <ul>
      <li>Language: {props.project.languages[0]}</li>
      <li>Description: {props.project.description}</li>
    </ul> 
  </div>
}

export default App;
```

Sample JSON for the above portfolio site:

```
{"projects":[
              {"name":"flashcards", "languages":["js"], "description": "Study Deck"},
              {"name":"portfolio website", "languages":["js"], "description": "What I have done"},
              {"name": "cool game", "languages": ["c#"], "description": "This was fun"} 
           ]}
```

## Databases

Installation:

```
sudo apt update
sudo apt install mysql-server
```

Logging into the db:

```
sudo mysql
```

In MySQL, creating and using a database, and creating a table:

```
CREATE DATABASE testDB;
USE testDB;
CREATE TABLE Persons (
               PersonID int,
               LastName varchar(255),
               FirstName varchar(255),
               Address varchar(255),
               City varchar(255)
               );
```

In MySQL, inserting and selecting data:

```
INSERT INTO Persons (PersonID, LastName, FirstName)  VALUES (0, 'Foster', 'Stephen');

SELECT * FROM Persons;
```

## Database + Express.js = JSON

Sample SQL code (see above).

Sample Express.js code:

```
const express = require('express')
const cors = require("cors") // importing the `cors` package
const app = express()
const port = 3000

app.use(cors()) // tells Express to use `cors`, and solves the issue

const knex = require('knex')({
  client: 'mysql',
  connection: {
    host : '127.0.0.1',
    port : 3306,
    user : 'root',
    password : 'password',
    database : 'demo'
  }
});



app.get('/', async (req, res) => {
  let data = await knex.select('*').from('Persons')
  res.send(data)
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})

```

NOTE: On a fresh MySQL installation, you'll have to run a special command in the MySQL prompt to allow Express.js to connect to the database with a name and password.  See this [Stack Overflow post](https://stackoverflow.com/questions/50093144/mysql-8-0-client-does-not-support-authentication-protocol-requested-by-server).  After this, if you want to run the MySQL prompt, you'll have to do it with a slightly different command:

```
sudo mysql -p
```


For your React code you'll do use the same code as when we fetched from Glitch, but your fetch command will use your EC2 instance's IP address instead of a glitch URL...

```
fetch('http://EC2-IP-ADDRESS:3000')
        .then((response) => response.json())
        .then((data) => {
          setData(data)
        });
```

**Can you modify the above to:**

1) Serve a different JSON structure?
2) Change the styling on how the data is displayed?


