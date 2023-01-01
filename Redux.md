# Redux

## Basic Data flow in Redux

1. An action is generated through user interaction at the view layer (callback from UI component emits or dispatch an action with a payload).
This action may be returned through actionCreator
2. These dispatched action are received and interpreted by reducer (event handler) that takes previous state and action type as parameter and return a new state.
3. Reducer update the centralized store with new state.
4. The store triggers the rendering the view layer according to the new state.
