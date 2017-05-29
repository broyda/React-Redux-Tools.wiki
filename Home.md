Note: These notes are my personal notes while I am learning React - may be incorrect or correct but not complete.

1. When createStore(rootReducer) is called, it executes all reducers.

2. A way to add space (just a space, nothing more than a space) in JSX
```
{' '}
```

3. **children** indicates whats inside the tag so, 'All' in the example below is a children 
```
  <FilterLink filter='SHOW_ALL'>All</FilterLink>

const FilterLink = ({
  filter,
  **children**
})
```

4. Spread operation in the context of passing props
```
<TodoApp
    {...store.getState()}
/>
```
mean being able to access state's **topmost properties** like state.todos and state.visibilityFilter

5. Creating pure presentation components help if you want to change the redux technology to something else, the presentation components need not be touched. Else, there would be changes in all files that has hooks to Redux.
