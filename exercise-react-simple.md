# React Exercises 2

## Show promise fulfillment

Implement a component for the React library that accepts a property `f` of type `()=>Promise<string>` and displays either the fulfillment value or the rejection reason of the promise resulting from evaluating `f`.

The component should also display a button that triggers the re-evaluation of the function `f` whenever clicked.
This button should be disabled while the promise returned by the last evaluation has not yet been resolved.

The component should respond to changes in the `f`
 property.

## State with undo

Implement the React hook function
```
useStateWithUndo<T>(initial: T): [observed: T, set: (T) => void, undo: () => void]
```

This hook is used to manage component state, returning an array with three elements: the current state value, a function to update the state value, and a function to set the state to its previous value (if there is no previous value, the current state remains unchanged).
It is suggested to maintain a first in, last out list (i.e., a stack) to store previous state values for use by the undo function.
