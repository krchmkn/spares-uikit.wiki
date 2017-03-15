## Usage

```jsx

// example index.js

import React from 'react';
import ReactDOM from 'react-dom';

// import Spares uikit List
import  from './list/List';

ReactDOM.render(
  <div>

    <List items={listItems} template={[
      [ {label: 'name', key: 'name'}, {label: 'name1', key: 'name'} ],
      [ {label: 'description', key: 'description'} ],
      [ {label: 'address', key: 'address'} ]
    ]}/>

  </div>
, document.getElementById('root'));

```

## PropTypes

```jsx

List.propTypes = {
  items: React.PropTypes.arrayOf(React.PropTypes.object).isRequired,
  template: React.PropTypes.arrayOf(
    React.PropTypes.arrayOf(
      React.PropTypes.shape({
        label: React.PropTypes.string.isRequired,
        key: React.PropTypes.string.isRequired // key in items
      })
    )
  )
};


```
