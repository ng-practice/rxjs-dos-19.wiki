> 💁‍♂️ Please make sure that you have started the Backend and the Client to check the impact of your changes.

## Map API todos correctly

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `query()`, use the map-Operator to convert the todo coming from the API

### Hint

- Use the helper methods of `Toolbelt` to convert the todos.

```ts
// todo.service.ts > TodoService > query
map(todos => todos.map(todoFromApi => this.toolbelt.deserialize(todoFromApi)) // yields Todo for client
```

## Optimize requests

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, apply the right operator to share the stream among multiple subscribers.

### Hint

- possible operators: `share`, `shareReplay`

![share subscription](./assets/multicast.png)

_Share stream among multiple subscribers_

## Fix settings dialogue

- Open up `apps/client/src/app/todos/todo-settings.service.ts`
- Make sure that the settings stream yields the most recent state.
- The settings dialouge should stop confusing the user.

### Bug | Steps to reproduce

- Open settings dialogue
- Notice that _Enable polling_ is checked
- Change the interval
- Close the dialogue
- Open the dialogue
- Notice that _Enable polling_ is not checked any more.

## Fetch todos frequently

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, set up an interval that fetches todos every 5 seconds.

### Hint

- possible operators: `timer`, `interval`, `exhaustMap`, `switchMap`, `concatMap`
- set up an interval stream
- switch from the interval to the stream loading todos

## Retry fetching todos

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, introduce a retry-mechanism that repeats loading todos if an error occurs.

### Hint

- possible operators: `retry`

## Retry fetching todos with delay

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, introduce a retry-mechanism that waits two seconds before the todos get loaded again

### Hint

- possible operators: `delay` ,`retryWhen`

## Control display of new todos (Handle Back pressure)

- Currently, todos get updated automatically. The problem is that the user might not have finished reading and gets confused by an unexpected update.
- That's why the user should be in charge to update the view by pressing a button
- Open up `apps/client/src/app/todos/todos.component.ts`
- In `ngOnInit`, configure a stream that emits the latest todos when ever the button `RELOAD` has been pressed.

### Hint

- possible operators: `merge`, `withLatestFrom`

!!! insert marble diagram

## Allow reloading when updates are available

- Currently the button is displayed all the time
- The user can press it no matter if there are new todos loaded.
- Make the button only show up if updates are available from the server.

### Hint

- possible operators: `merge`, `mapTo`

## Configure polling interval

- Open `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently`, consume the settings stream from `todo-settings.service.ts` and use the incoming value of `pollingInterval` loading todos
- Open your app & change the interval in the settings dialogue. Notice, that changing the settings instantly has an effect in which interval new todos are loaded.

### Hint

- possible operators: `switchMap`

## Toggle polling

- Open `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently`, consume the settings stream from `todo-settings.service.ts` and use the incoming value of `pollingInterval` loading todos
- Open your app & enable/disable polling. Notice, that loading the stops/starts right after applying the change.
