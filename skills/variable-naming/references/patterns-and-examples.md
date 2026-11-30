# Variable Naming Patterns, Examples, and Sources

Reference companion to [SKILL.md](../SKILL.md). Consult when you need concrete before/after illustrations, language casing rules, or refactoring examples.

## 1. Language Casing Conventions

Follow the target language and repository style guide (e.g., Google Style Guides, PEP 8):

| Convention | Examples | Typical Usage |
| :--- | :--- | :--- |
| `camelCase` | `userName`, `isActive`, `calculateTotal` | Variables & functions in JavaScript, TypeScript, Java |
| `snake_case` | `user_name`, `is_active`, `calculate_total` | Variables & functions in Python, Ruby, Rust |
| `PascalCase` | `UserProfile`, `AppHeader`, `PromotionService` | Classes, types, interfaces, React components |
| `kebab-case` | `main-container`, `user-profile` | CSS classes, filenames, URL slugs, CLI flags |
| `CONSTANT_CASE` | `MAX_RETRIES`, `API_URL` | Module/global constants |

## 2. Type- and Role-Specific Examples

### Arrays, Collections, and Iterators

```js
// Bad: singular name hides that this is a collection
const fruit = ['apple', 'banana', 'cucumber'];

// Okay: type suffix works, but redundant and less idiomatic
const fruitArr = ['apple', 'banana', 'cucumber'];

// Good: plural signals a collection
const fruits = ['apple', 'banana', 'cucumber'];

// Great: signals an array of strings, leaving `fruits` for domain objects
const fruitNames = ['apple', 'banana', 'cucumber'];
const fruits = [
  { name: 'apple', genus: 'malus' },
  { name: 'banana', genus: 'musa' },
];

// Iteration: singular parameter matching the plural collection
// Bad
const newFruits = fruits.map(x => doSomething(x));
// Good
const newFruits = fruits.map(fruit => doSomething(fruit));
```

### Booleans and Predicate-Result Name Collisions

```js
// Bad: ambiguous whether verb, state, or noun
const open = true;
const write = true;
const fruit = true;

// Good: question-like prefixes signal boolean values
const isOpen = true;
const canWrite = true;
const hasFruit = true;

// Resolving collision between a predicate function and its boolean result:
// Awkward: function took `hasFruit`, forcing an ugly variable name
const hasFruit = (user, fruitName) => user.fruits.includes(fruitName);
const x = hasFruit(user, 'apple');

// Clean: prefix the predicate with `check` or `get`
const checkHasFruit = (user, fruitName) => user.fruits.includes(fruitName);
const hasFruit = checkHasFruit(user, 'apple');
```

### Numbers

```js
// Bad: bare plural reads like a collection rather than a count
const pugs = 3;

// Good: quantitative words immediately signal a numeric value
const minPugs = 1;
const maxPugs = 5;
const totalPugs = 3;
```

### Functions and Conversions

```js
// Bad: noun-only or redundant type suffix
userData(userId);
userDataFunc(userId);
totalOfItems(items);

// Good: verb + noun (`actionResource`)
getUser(userId);
calculateTotal(items);

// Good: `to<Target>` for value conversions / transformations
toDollars('euros', 20);
toUppercase('a string');
```

### Goldilocks Specificity and Contextual Scope

```js
// Bad: too vague
let name = 'Alaa';
let data = fetchUserData();

// Bad: bloated with redundant context and type noise
let userAccountDisplayNameString = 'Alaa';

// Good: concise and specific
let displayName = 'Alaa';
let userProfile = fetchUserData();

// Context disambiguates short domain names naturally:
// In shoppingCart module:
let total = calculateTotal(items);
// In paymentProcessor module:
let total = amount + tax;
```

### Acceptable Short-Name Exceptions

```js
// Acceptable: tightly scoped, universally understood loop/math idioms
for (let i = 0; i < users.length; i++) { /* ... */ }
const distance = Math.hypot(x2 - x1, y2 - y1);

// Unacceptable: domain objects or external resources
const x = connectToDatabase(); // Never do this
```

## 3. Scope Discipline and Control-Flow Clarity

Keep variables near their use and scoped to the smallest block so readers see the main story immediately (adapted from *The Art of Code*, Section 2.4):

```java
public String buildPromotionalEmailContent(long userId) {
  String emailContent;
  User user = userService.findUserById(userId);
  boolean isUserBirthday = isToday(user.getBirthday());

  if (isUserBirthday) {
    List<Promotion> birthdayPromotions =
      promotionService.getPromotionsFor(user);
    emailContent = birthdayPromotionEmailFor(user, birthdayPromotions);
  } else {
    List<Promotion> standardPromotions =
      promotionService.getPromotionsFor(user);
    emailContent = regularPromotionEmailFor(user, standardPromotions);
  }
  return emailContent;
}
```

Key takeaways illustrated above:
- **Role clarity**: `user`, `isUserBirthday`, `birthdayPromotions`, `standardPromotions`, and `emailContent` each read like clear characters in the method's story.
- **Localized scope**: `birthdayPromotions` and `standardPromotions` live only inside the branch that uses them.
- **No synonym drift**: `user` stays `user` throughout (never switching to `client` or `visitor`).

## 4. Naming as Quality Grouping (Architectural Refactoring)

When a class, module, or variable feels impossible to name cleanly (for example, a bloated helper class accumulating unrelated operations with inconsistent signatures), renaming alone will not fix readability.

Follow this top-down reset before renaming:

1. **Zoom out to algorithm flow**: Write the high-level phases and transitions in brief pseudocode (inputs → phases → output).
2. **Identify cohesive symbols**: Group low-level mechanics into single-purpose abstractions that hide auxiliary steps—the same way computer architecture abstracts raw logic gates into an adder or ALU symbol (e.g., replacing scattered symmetry computations with a single query symbol `symlist(v1, v2)`).
3. **Standardize interfaces**: Align argument order and return shapes across related methods so callers do not have to mentally reload the module every session.
4. **Unpack and name**: Assign names that directly mirror the high-level flow so future readers can map code back to domain intent in seconds.

## 5. Synthesized Source References

- Richard Tan, *The art of naming variables* (HackerNoon / Medium mirror `52f44de00aad`, 2018): type-specific rules for arrays, singular loop parameters, boolean prefixes, `check`/`get` predicate collision resolution, numeric qualifiers, `actionResource` and `to*` functions, and codebase consistency.
- *The Art of Code*, Section 2.4 — *Variable naming* (Manning liveBook): storytelling role of names, warning against careless edits, domain vocabulary consistency, verb-led action lambdas, localized scope, and minimizing unnecessary temporaries.
- Alaa Taieb, *The Art of Naming Variables: How to Write Code That Speaks Human* (2025): clear/consistent/predictable goals, language casing table, Goldilocks specificity, module context, OOP vs. FP naming idioms, intentional short-name exceptions, and linter/style-guide enforcement.
- Sarah Hong, *The art of naming variables* (2024): reducing code-brain-reloading cost in large codebases, naming as "quality grouping" (computer architecture ALU analogy), and stepping back to high-level pseudocode before unpacking and naming.
