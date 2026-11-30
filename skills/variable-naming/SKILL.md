---
name: variable-naming
description: >-
  Guides coding agents to choose clear, consistent, domain-aligned names for
  variables, functions, parameters, and abstractions. Activate when writing
  new modules, refactoring hard-to-read or complex logic, reviewing code for
  readability, or resolving inconsistent identifier naming across a codebase.
---

# Variable Naming Skill

Apply this workflow whenever naming identifiers in new code or refactoring existing code so the logic reads clearly without explanatory comments.

For extended before/after code examples, casing tables, and worked refactorings, read [patterns-and-examples.md](./references/patterns-and-examples.md).

## Step 1: Align With the Codebase First

Consistency with the surrounding codebase takes priority over stylistic preference.

1. **Match local casing conventions**: Follow the language and repository style (`camelCase`, `snake_case`, `PascalCase`, `CONSTANT_CASE`, `kebab-case`) and any configured linter rules (e.g., ESLint, Ruff, Pylint).
2. **Reuse the existing domain glossary**: Inspect nearby files before minting names. Pick one term per concept and never drift across synonyms:
   - Entities: do not mix `user`, `client`, and `visitor` for the same concept.
   - Actions: do not mix `getUserById` and `fetchUserById` for identical retrieval semantics.
3. **Match the codebase paradigm**:
   - **OOP**: Name around real-world domain entities and attributes (`order.total`, `product.price`).
   - **Functional**: Name around transformations and data flow (`filterUsers`, `calculateAverage`, `toDollars`).

## Step 2: Check Grouping and Scope Before Naming

Treat difficulty finding a clean name as a **structural smell**, not just a vocabulary problem.

1. **Step back when stuck**: If a variable, function, or class is hard to name cleanly, pause and sketch the high-level algorithm or workflow in plain steps. Identify the single cohesive responsibility each unit represents—like bundling logic gates into a named hardware block (e.g., an ALU)—then refactor and unify its argument/return conventions before finalizing names.
2. **Minimize variable scope**: Declare variables close to their first use and inside the narrowest enclosing block (`if`/`else`, loop, helper).
3. **Eliminate noisy temporaries**: Remove redundant intermediate variables that clutter control flow without clarifying meaning.

## Step 3: Name by Type, Role, and Context

Every name must answer: *"What exact value does this hold, and what is its role here?"*

| Kind | Rule | Good | Avoid |
| :--- | :--- | :--- | :--- |
| **Data / Scalars** | Specific domain noun; no vague placeholders or redundant type suffixes | `userProfile`, `currentDate`, `displayName` | `data`, `info`, `tmp`, `stuff`, `d`, `displayNameString` |
| **Collections** | Plural noun; add element-kind noun when primitives vs. objects would be ambiguous | `fruits` (objects), `fruitNames` (strings), `birthdayPromotions` | `fruit`, `fruitArr`, `list1` |
| **Iteration items** | Singular form of the collection name | `fruits.map(fruit => ...)` | `fruits.map(x => ...)` |
| **Booleans** | Question-like prefix (`is`, `has`, `can`, `should`) | `isOpen`, `hasPermission`, `canWrite`, `isUserBirthday` | `open`, `write`, `flag`, `fruit` |
| **Predicate + Boolean pairs** | Prefix predicate functions with `check` or `get` when the stored result needs the `is`/`has` name | `const hasFruit = checkHasFruit(user, 'apple')` | `const x = hasFruit(user, 'apple')` |
| **Numbers** | Quantitative qualifier (`min`, `max`, `total`, `count`, `limit`) rather than a bare plural | `minPugs`, `maxPugs`, `totalPugs` | `pugs = 3` |
| **Functions** | `verb + noun` (`actionResource`); use `to<Target>` for value conversions | `getUser`, `calculateTotal`, `toDollars`, `toUppercase` | `userData`, `userDataFunc`, `totalOfItems` |
| **Action lambdas** | Verb-led names reflecting the action performed | `sendReminder`, `validateInput` | `fn`, `cb`, `handler1` |

### Calibrate Context Length

- **Use surrounding context**: Don't repeat the enclosing module, class, or type unnecessarily (`total` inside a cart module or `user.name` on a `User` object is already clear).
- **Avoid both extremes**: Reject overly terse (`name`) and overly verbose (`userAccountDisplayNameString`) forms in favor of the concise middle ground (`displayName`).
- **Permitted short-name exceptions**: Single-letter identifiers are acceptable *only* in tightly scoped, universally recognized idioms—loop indices (`i`, `j`) and math/coordinate variables (`x`, `y`). Never use them for domain entities or resources (e.g., database connections, payloads).

## Step 4: Verify Naming Quality

Before finishing a change or refactoring pass, run these checks on modified identifiers:

1. **Self-documentation check**: Re-read the changed block without comments. If a variable or function still needs an inline comment just to explain *what* it holds or does, rename it (or split the abstraction).
2. **Synonym & pattern grep**: Search sibling files for the domain nouns and action verbs you introduced to confirm consistent vocabulary (`get*` vs. `fetch*`, `user` vs. `client`).
3. **Type-signal audit**: Confirm booleans read as questions, collections are plural, loop items are singular, numbers use quantitative words, and functions start with verbs.
4. **Scope check**: Verify no variable is declared broader than needed and no awkward name is hiding a multi-purpose function or class.
5. **Automated checks**: Run the repository's configured linter and typechecker (e.g., ESLint, Ruff/Pylint, `tsc`) if present, and confirm naming rules pass without new warnings.
