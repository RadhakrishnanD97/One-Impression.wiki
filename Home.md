# **1.**
List component will render the list of items. It will call SingleListItem for every item in items array and render li tag.


# **2.**
 - SetState declaration is wrong. First argument will be state variable name and second argument will be state variable update function.
 - Declared all prop variables in function arguments that I changed to Destructuring assignment.
 - Key is not used in li tag. Now I have added key prop for each list item.


# **3.**
`import React, { useState, useEffect, memo } from 'react'`
```import PropTypes from 'prop-types'```

```// Single List Item```
```const WrappedSingleListItem = (props) => {```
```const { index, isSelected, onClickHandler, text, id } = props;```
  ```return (```
    ```<li key={id} style={{ backgroundColor: isSelected ? 'green' : 'red' }} onClick={onClickHandler(index)}>```
      ```{text}```
    ```</li>```
  ```)```
```}```

```WrappedSingleListItem.propTypes = {```
  ```index: PropTypes.number,```
  ```isSelected: PropTypes.bool,```
  ```onClickHandler: PropTypes.func.isRequired,```
  ```text: PropTypes.string.isRequired,```
  ```id: PropTypes.string.isRequired```
```}```

```const SingleListItem = memo(WrappedSingleListItem)```

```// List Component```
```const WrappedListComponent = (props) => {```
  ```const { items } = props;```
  ```const [selectedIndex, setSelectedIndex] = useState(null)```

  ```const handleClick = (index) => {```
    ```setSelectedIndex(index)```
  ```}```

  ```return (```
    ```<ul style={{ textAlign: 'left' }}>```
      ```{items.map((item, index) => (```
        ```<SingleListItem onClickHandler={(event) => handleClick(event)} id={item.id} text={item.text} index={index} isSelected={selectedIndex} />```
      ```))}```
    ```</ul>```
  ```)```
```}```

```WrappedListComponent.propTypes = {```
  ```items: PropTypes.array(```
    ```PropTypes.shapeOf({```
      ```text: PropTypes.string.isRequired```
      ```id: PropTypes.string.isRequired```
    ```})```
  ```)```
```}```

```WrappedListComponent.defaultProps = {```
  ```items: null```
```}```

```const List = memo(WrappedListComponent)```

```export default List```