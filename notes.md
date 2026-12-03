## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

Each call to makeCounter() creates its own separate count variable, so other() starts fresh at 1.

## Hoisting

Uncaught ReferenceError: Cannot access 'isPass' before initialization
Function declarations are hoisted completely, whereas arrow functions stored in const cannot be called before they are defined.