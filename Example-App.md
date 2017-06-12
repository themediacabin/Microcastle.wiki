```
import React, { Component } from 'react';
import { createStore, combineReducers, compose, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import I from 'immutable';
import Microcastle from 'microcastle';
import thunk from 'redux-thunk';

const reducer = combineReducers({
  microcastle: Microcastle.MicrocastleStore.reducer,
});

//value: {title: 'anjkfsah'}
const handleNew = (value) => {
  console.log('handled edit', type, value);
  return Promise.resolve({'id': value});
}

//value: {title: 'anjkfsah'}
//info: {id: 'someID'}
const handleEdit = (value, info) => {
  console.log('handled edit', value, info);
  return Promise.resolve(value);
};

const schemas = {
  text: { //schema 
    attributes: { //list of fields
      title: { type: 'text', },
    },
    onNew: handleNew,
    onEdit: handleEdit,
  },
};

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


class UnconnectedSomeText extends Component {
  render() {
    const text = this.props.mcGetAttribute('text', 'default', 'title');
    return <div>
      {text}
      <Microcastle.Button.EditAttribute
        visible={true}
        schema='text'
        entry='default'
        attribute='title'
      />

    </div>;
  }
}
const SomeText = Microcastle.MicrocastleConnect(["text"])(UnconnectedSomeText);

class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <div>
          <Microcastle.MicrocastleEditor schemas={schemas} />
          <SomeText />
        </div>
      </Provider>
    );
  }
}

export default App;

```