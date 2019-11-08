# Functional Components
```
import React from "react";

const Person = props => (
 <div>
  <h1>Hello, {props.name}</h1>
 </div>
);

export default Person;`
```
***
# Class Components
```
import React, { Component } from "react";

class Person extends Component {
  constructor(props){
    super(props);
    this.state = {
      myState: true;
    }
  }
  
  render() {
    return (
      <div>
        <h1>Hello Person</h1>
      </div>
    );
  }
}

export default Person;
```
[functional components vs react components](https://programmingwithmosh.com/react/react-functional-components/)
