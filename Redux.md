# What is Redux
* It is a library that help you to manage the state of your project.
* Redux is a simplified and lightweight implementation of **Flux** architecture that provides a clean and elegant solution.
* Manage the application state in a predictable way.

## Benefits
* Predictable application state
* Decouple architecture 
* Testability TDD (Complex and error prompt)
* Great tool
* Undo / Redo

## When Use
* If you are using medium to large single page application with complex views and data flows
* Independent copies of the same data in multiple places
* multiple views that need to work with the same data and be in sync.
* Data can be updated by multiple users
* Data can be updated by multiple actors. For example, data can be changed by user actions or server.

# Building Blocks
## Store
* It is a single JS object that contains the state of application
* Many components can use one store, if one component modify the slice, the changes immediately visible to other components. 
* It does not consume too much memory unless you are storing 10000 or more objects in store
## Actions
* Plain JS objects that represents something has happened 
* It is more like events 
* Use a type property to specify the type of each action. Action can have additional properties related to the event that just happened.
## Reducer
* A function that specifies how the state changes in response to the action.
* reducer does not modify the **state**, it returns the **new state**

### Pure Function
* Same Input / Same Output
* No Side effects 
* `function increment(input){`
    `return {count: input.count + 1};`
`}`
* Benefits
* * Easy to test 
* * Easy Undo / Redo 
* * Time travel debugging 
* Reducer
* * `function reducer(state, action){`
      `switch(action.type){`
          `case('INCREMENT'): return {count: input.count + 1}; `
      `}`
   `}`
### Immutable Object
* npm install immutable --save

### Data Flow
Action -> Store (update state internally) -> Reducer (return new state)

# Install Redux
* ngrx/store: github.com/ngrx/store
* ng2-redux: github.com/angular-redex/ng2-redux
## Steps
* ng --version (make sure latest version 1.0.0-beta)
* if cli older version (npm install angular-cli -g)
* **npm install redux ng2-redux --save**
* npm install 
* ng serve
## Implementation
* under app folder create file named 'store.ts'
`import { Map  } from 'immutable';`
``export interface IAppState{``
    `counter: number;`
    `messagging?: {newMessages:number}`
``}``
``export const INITIAL_STATE : IAppState = {counter: 0, messaging{newMessages: 5}}``

``export function rootReducer(state:IAppState,action): IAppState{``
   ``switch(action.type){``
      ``case INCREMENT :``
         //return {counter: state.counter + 1};
           return tassign(state, {counter: state.counter + 1});      
   ``}``
    ``return state;``
``}``

* under app folder create file named 'actions.ts'
`export const INCREMENT = 'INCREMENT';`
* app.module.ts
`import { NgRedux, NgReduxModule } from 'ng2-redux'`
`import { IAppState, rootReducer } from './store'`
`imports:[ngReduxModule]`
import: { fromJs, Map } from 'immutable';
`constructor(ngRedux: NgRedux<IAppState>){`
   `ngRedux.configureStore(rootReducer, fromJs(INITIAL_STATE))`
`}`
* app.component.html
`<p> Counter: {{count | async }} </p>`
`<button (click)="increment()">increment</button>`

* app.component.ts
`import { NgRedux, select } from 'ng2-redux';`
`import { IAppState} from './store';`

` @select('counter') count;`
 `@select(['messaging', 'newMessages'] ) newMessages;`
 `@select((s: IAppState) => s.messaging.newMessages ) newMessagesCount;`

`constructor(private ngRedux: NgRedux<IAppState>){
}`
`increment(){`
    `this.ngRedux.dispatch({type: INCREMENT});`
`}`