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

## Fetch todos frequently

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, set up an interval that fetches todos every 5 seconds.

## Retry fetching todos

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, introduce a retry-mechanism that repeats loading todos if an error occurs.

## Retry fetching todos with delay

- Open up `apps/client/src/app/todos/todo.service.ts`
- In `loadFrequently()`, introduce a retry-mechanism that waits two seconds before the todos get loaded again

## Control display of new todos (Handle Back pressure)

## Allow reloading when updates are available

## Fix settings dialogue

### Bug | Steps to reproduce

- Open settings dialogue
- Notice that _Enable polling_ is checked
- Change the interval
- Close the dialogue
- Open the dialogue
- Notice that _Enable polling_ is not checked anymore

## Configure polling interval

## Toggle polling

