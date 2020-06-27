## Folder Organisation 

```
/node_modules
/public 
 | index.html(bundle)
 | ...
/src 
 |
 | components
```

* We will delete the folder `/src` and rebuild it like this : 

```
/src 
| /components 
|     App.js
```

* React is based on single page components, everything is builded in the same index using `nesting`


* We will Create our first components (the main) using `ES6` : 

```
import React from 'react';

class App extends React.Component{

    render(){

        return(
            <diV>
            <h3>Item lists</h3>
            <div>Waiting for Build</div>
            </diV>
            
        );
    }
}
export default App
```
`class App extends React.Component` : ES6 annotation for making all the app oriented programmed, the main component may render the elment into index

`render()` : print the element into the UI

* All the elements are written with `JSX` : `JAVASCRIPT XML` so we can use `React.createElement(component,props,...children)`

* To use our `class` we need to export it `export default App`

* Using the component `App` we should create a file called  `/src/index.js` and add the followings : 

```
import React from 'react';
import ReactDom from 'react-dom';
import App from './components/App';

ReactDom.render(<App />,document.getElementById('root'));
//id root is in public index.html <div id="root"></div>

```

`ReactDom` allow us to manipulate the virtual DOM of the browser, isn't magic 🎃 

* How things are compiled : 

![Compiling Algorithm](https://github.com/tijaniabdellatif/all_React/blob/master/img_hints/)

# Usefull links : 

[Component Logic](https://reactjs.org/docs/thinking-in-react.html)

[Using Component ](https://fr.reactjs.org/docs/react-component.html)









