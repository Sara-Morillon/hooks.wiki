`useSort` offers an easy way to apply local filters to a set of local data.

## Example

```tsx
import { useSort } from '@saramorillon/hooks'

interface IData {
  name: string
  age: number
}

const data: IData[] = [
  { name: 'Zola Ray', age: 30 },
  { name: 'Arlo Curtis', age: 32 },
]

function MyComponent() {
  const { rows, state, filter } = useSort<IData>(data)

  return (
    <table>
      <thead>
        <tr>
          <th>Name</th>
          <th>Age</th>
        </tr>

        <tr>
          <td>
            <input value={state.name} onChange={(e) => filter('name', e.target.value)} />
          </td>
          <td>
            <input type="number" value={state.age} onChange={(e) => filter('age', e.target.value)} />
          </td>
        </tr>
      </thead>

      <tbody>
        {rows.map((row) => (
          <tr>
            <td>{row.name}</td>
            <td>{row.age}</td>
          </tr>
        ))}
      </tbody>
    </table>
  )
}
```

## API

```typescript
useSort<T>(data: T[], initialSort?: ISortItem<T>[]): ISorted<T>
```

### Arguments

`data: T[]` - the data that the sort will by applied to.

`initialSort?: ISortItem<T>[]` - the initial sort, default to an empty array.

### Returns

`ISorted<T, F>` - an object containing:

- `rows: T[]` - the sorted rows.
- `state: Partial<F>` - the sort state
- `sort: (field: keyof T, dir?: 'asc' | 'desc') => void` - a function to apply a sort to a field