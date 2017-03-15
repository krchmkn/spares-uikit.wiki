## Usage

```jsx

// example index.js

import React from 'react';
import ReactDOM from 'react-dom';

// import Spares uikit ListWithImage
import  from './list_with_image/ListWithImage';

ReactDOM.render(
  <div>

    <ListWithImage items={listWithImageItems} template={{
      header: 'name',
      pageLink: 'pagelink',
      image: 'image',
      description: 'description',
      labels: [
        {label: 'first line', key: 'label1'},
        {label: 'second line', key: 'label2'},
        {label: 'first line1', key: 'label1'},
        {label: 'second line2', key: 'label2'}
      ]
    }}/>

  </div>
, document.getElementById('root'));

```

## PropTypes

```jsx

ListWithImage.propTypes = {
  items: React.PropTypes.arrayOf(React.PropTypes.object).isRequired,
  template: React.PropTypes.shape({
    header: React.PropTypes.string.isRequired,
    pageLink: React.PropTypes.string.isRequired,
    image: React.PropTypes.string.isRequired,
    description: React.PropTypes.string.isRequired,
    labels: React.PropTypes.arrayOf(
      React.PropTypes.shape({
        label: React.PropTypes.string.isRequired,
        key: React.PropTypes.string.isRequired // key in items
      })
    )
  })
};


```
