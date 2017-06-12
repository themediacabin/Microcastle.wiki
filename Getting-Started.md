## Setting Up Microcastle

to set up microcastle in your project

`npm install microcastle --save`

you also need

`npm install redux redux-thunk react-redux immutable --save`

import it in your project

```
import React, { Component } from 'react';
import { createStore, combineReducers, compose, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import I from 'immutable';
import Microcastle from 'microcastle';
import thunk from 'redux-thunk';
```

connect the editor and the database to your reducers

```
const reducer = combineReducers({
  microcastle: Microcastle.MicrocastleStore.reducer,
});
```

setup an initial state for both in your redux store

```
const store = createStore(reducer, {
  microcastle: I.fromJS({
    data: { // Put defualt data here
      text: { // Schema
        default: { // Entry
          title: 'Hello World', // Attribute with value
        }
      },
    },
    editor: {},
  }),
}, compose(  
  applyMiddleware(thunk)
));
```

define the schemas you are going to use

```
const mySchemas = {
  People: {
    attributes: {
      job: {
        type: 'text',
      },
      lastName: {
        type: 'text',
      },
    },
    onNew: handleNewFn,
    onEdit: handleEditFn,
  },
};
```

then include the editor component somewhere at the top of your react app but below your redux provider

```
<Provider store={store}>
  <div>
    <Microcastle.MicrocastleEditor schemas={schemas} />
    <SomeComponents />
  </div>
</Provider>
```

now you need to actually use it in your site

## Using It On Your Site

Connect your component to the microcastle schemas it needs

```
class UnconnectedComponent extends Component {
  render() {
    const title = this.props.mcGetAttribute('People', 'default', 'title');
    return <div>
      {title}
      <Microcastle.Button.Create
        text="Create A Text"
        visible={true}
        schema='title'
      />

    </div>;
  }
}

const connectedComponent = Microcastle.MicrocastleConnect(["People"])(UnconnectedComponent);
```

your component will then have a prop called microcastle (the dispatch method too) that can be used to get data

`const bobsJon = this.props.mcGetAttribute('People', 'Bob', 'job');`

and to open the editor use a button

```
<Microcastle.Button.EditAttribute
  text="Create A Text"
  visible={true}
  schema='title'
  entry='default'
  attribute='title'
/>
```

it's as simple as that 🌚
