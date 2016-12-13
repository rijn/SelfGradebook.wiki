Every course has a description structure, which contains many entries. Each entry could be a category or an item based on which property it has.

## Types

### List

```
{
  key: 'Exam',
  list: [
    {
      key: 'Exam 1 Combinational Design',
      proportion: 10,
      max: 100
    },
    {
      key: 'Exam 2 FSM',
      proportion: 5,
      max: 100
    }
  ]
}
```

### Iteration

```
{
  key: 'Lab',
  iteration: {
    start: 1,
    num: 15,
    proportion: 25 / 15,
    max: 100
  }
}
```

### Item

```
{
  key: 'Final',
  proportion: 10,
  max: 100
}
```

## Example

```
{
  code: 'CS233',
  name: 'Computer Architecture',
  term: 'Fall 2016',
  flatten: {},
  score: {},
  value: {},
  policy: {
    key: 'CS233',
    list: [
      {
        key: 'Lab',
        iteration: {
          start: 1,
          num: 15,
          proportion: 25 / 15,
          max: 100
        }
      },
      {
        key: 'Web Homework',
        proportion: 5,
        max: 100
      },
      {
        key: 'Final',
        proportion: 10,
        max: 100
      },
      {
        key: 'Attendance',
        list: [
          {
            key: 'iClickers',
            proportion: 3,
            max: 100
          },
          {
            key: 'Quizzes',
            iteration: {
              start: 1,
              num: 15,
              max: 10,
              proportion: 2 / 15,
              func (input) {
                if (input < 0) input = 0
                if (input > 13) input = 13
                if (input <= 10) {
                  return (input / 10)
                } else {
                  return 1 + (input - 10) / 3 * (2 / 15) / (2 / 15)
                }
              }
            }
          }
        ]
      }
    ]
  }
}
```