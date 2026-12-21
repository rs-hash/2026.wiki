# 1. Group / aggregate

Bucket items by a key, then compute something per bucket.
1. Group by department, then min/max/avg salary
1. Count occurrences of each word or category
1. Total order amount per user
1. Group by month from a date field
1. Most frequent element (mode)
1. Tool: reduce into an object or Map, or Object.groupBy.

Here are all 8 JavaScript grouping problems listed with their Input, Expected Output, Solution, and a brief Explanation—all running in \(O(n)\) time and \(O(n)\) space.

## 1. Basic Grouping by Property

Group an array of objects into a dictionary keyed by a single string property.

Input:

```js
const users = [
  { id: 1, role: 'admin', name: 'Alice' },
  { id: 2, role: 'user', name: 'Bob' },
  { id: 3, role: 'admin', name: 'Charlie' }
];
```
Expected Output:

```js
{
  admin: [
    { id: 1, role: 'admin', name: 'Alice' },
    { id: 3, role: 'admin', name: 'Charlie' }
  ],
  user: [
    { id: 2, role: 'user', name: 'Bob' }
  ]
}
```
Solution:
```js
const groupedByRole = users.reduce((acc, user) => {
  (acc[user.role] ??= []).push(user);
  return acc;
}, {});
```

## Explanation:
* Start with an empty accumulator object {}.
* Use the logical nullish assignment operator (??=) to create an empty array [] if acc[user.role] does not exist yet, then push the current user object into it.
* Note: In modern runtimes (ES2024+), Object.groupBy(users, (u) => u.role) achieves the same result.

***

## 2. Grouping by Computed Condition (Bucketing)

Group items using a dynamic key derived from a value (e.g., age ranges, pass/fail, price tiers).
Input:
```js
const scores = [
  { student: 'Amy', score: 92 },
  { student: 'Ben', score: 58 },
  { student: 'Cara', score: 76 },
  { student: 'Dan', score: 85 }
];
// Rule: >= 80 -> 'high', >= 60 -> 'mid', < 60 -> 'low'
```
Expected Output:
```js
{
  high: [
    { student: 'Amy', score: 92 },
    { student: 'Dan', score: 85 }
  ],
  low: [
    { student: 'Ben', score: 58 }
  ],
  mid: [
    { student: 'Cara', score: 76 }
  ]
}
```
Solution:
```js
const getBucket = (score) => {
  if (score >= 80) return 'high';
  if (score >= 60) return 'mid';
  return 'low';
};

const groupedScores = scores.reduce((acc, item) => {
  const key = getBucket(item.score);
  (acc[key] ??= []).push(item);
  return acc;
}, {});
```

Explanation:
* Extract the bucketing logic into a helper function getBucket that maps a numeric score to a string label ('high', 'mid', or 'low').
* Use that computed label as the dynamic key on the accumulator object and append the student object.

***

## 3. Grouping + Value Mapping (Projection)

Group by a key, but store only a specific extracted value instead of the entire object.
Input:
```js
const orders = [
  { orderId: 101, customer: 'Alice', item: 'Laptop' },
  { orderId: 102, customer: 'Bob', item: 'Mouse' },
  { orderId: 103, customer: 'Alice', item: 'Keyboard' }
];
```
Expected Output:
```js
{
  Alice: ['Laptop', 'Keyboard'],
  Bob: ['Mouse']
}
```
Solution:
```js
const itemsByCustomer = orders.reduce((acc, { customer, item }) => {
  (acc[customer] ??= []).push(item);
  return acc;
}, {});
```
Explanation:
* Destructure customer and item directly in the reduce callback parameters.
* Instead of pushing the entire order object, push only the projected item string into acc[customer].

***

## 4. Grouping + Count / Sum Aggregation

Group by a category and reduce each group down to a numeric summary (frequency count or total sum).
Input:
```js
const expenses = [
  { category: 'Food', amount: 15 },
  { category: 'Travel', amount: 40 },
  { category: 'Food', amount: 25 },
  { category: 'Utilities', amount: 100 }
];
```
Expected Output (Sum):
```js
{
  Food: 40,
  Travel: 40,
  Utilities: 100
}
```
Solution:
```js
const totalByCategory = expenses.reduce((acc, { category, amount }) => {
  acc[category] = (acc[category] ?? 0) + amount;
  return acc;
}, {});
```
Explanation:
* Instead of initializing each key to an array, initialize it to 0 using (acc[category] ?? 0).
* Add amount to the running total on each pass (for a frequency count instead of a sum, replace + amount with + 1).

***

## 5. Grouping by Multiple Keys (Composite Key or Nested)

Group items where uniqueness depends on two properties combined (e.g., department and level).
Input:
```js
const employees = [
  { name: 'Eva', dept: 'Eng', level: 'Senior' },
  { name: 'Liam', dept: 'Eng', level: 'Junior' },
  { name: 'Noah', dept: 'Eng', level: 'Senior' },
  { name: 'Mia', dept: 'Design', level: 'Senior' }
];
```
Expected Output (Composite Key):
```js
{
  'Eng|Senior': [
    { name: 'Eva', dept: 'Eng', level: 'Senior' },
    { name: 'Noah', dept: 'Eng', level: 'Senior' }
  ],
  'Eng|Junior': [
    { name: 'Liam', dept: 'Eng', level: 'Junior' }
  ],
  'Design|Senior': [
    { name: 'Mia', dept: 'Design', level: 'Senior' }
  ]
}
```
Solution:
```js
const groupedEmployees = employees.reduce((acc, emp) => {
  const compositeKey = `${emp.dept}|${emp.level}`;
  (acc[compositeKey] ??= []).push(emp);
  return acc;
}, {});
```
Explanation:
* Combine dept and level into a single string key using a delimiter (|) that will not appear in the data values themselves.
* Group items under compositeKey just like a single-property lookup.

***

## 6. Grouping by Nested Property + Missing Key Fallback

Safely group by a deeply nested property, falling back to 'unknown' if the path is null or undefined.
Input:
```js
const events = [
  { id: 1, meta: { browser: 'Chrome' } },
  { id: 2, meta: null },
  { id: 3, meta: { browser: 'Firefox' } },
  { id: 4 }
];
```
Expected Output:
```js
{
  Chrome: [{ id: 1, meta: { browser: 'Chrome' } }],
  unknown: [
    { id: 2, meta: null },
    { id: 4 }
  ],
  Firefox: [{ id: 3, meta: { browser: 'Firefox' } }]
}
```
Solution:
```js
const groupedEvents = events.reduce((acc, event) => {
  const browser = event.meta?.browser ?? 'unknown';
  (acc[browser] ??= []).push(event);
  return acc;
}, {});
```
Explanation:
* Optional chaining (event.meta?.browser) safely evaluates to undefined instead of throwing a TypeError when meta is null or missing.
* The nullish coalescing operator (??) catches both null and undefined and assigns 'unknown' as the fallback key.

***

## 7. Grouping by Array-Valued Property (Many-to-Many)

Each item contains an array of tags/categories and must appear under every matching key.
Input:
```js
const articles = [
  { title: 'JS Closures', tags: ['js', 'frontend'] },
  { title: 'CSS Grid', tags: ['css', 'frontend'] },
  { title: 'Node Streams', tags: ['js', 'backend'] }
];
```
Expected Output:
```js
{
  js: [
    { title: 'JS Closures', tags: ['js', 'frontend'] },
    { title: 'Node Streams', tags: ['js', 'backend'] }
  ],
  frontend: [
    { title: 'JS Closures', tags: ['js', 'frontend'] },
    { title: 'CSS Grid', tags: ['css', 'frontend'] }
  ],
  backend: [
    { title: 'Node Streams', tags: ['js', 'backend'] }
  ]
}
```
Solution:
```js
const articlesByTag = articles.reduce((acc, article) => {
  for (const tag of article.tags) {
    (acc[tag] ??= []).push(article);
  }
  return acc;
}, {});
```
Explanation:
* Because each article belongs to multiple groups, loop over article.tags inside the reduce callback.
* Push a reference to the article into every corresponding tag bucket in acc.

***

## 8. Grouping into an Array of Group Objects (Reshaping)

Instead of returning a lookup object { key: [...] }, return a structured array of group summaries—common for UI lists and charts.
Input:
```js
const transactions = [
  { date: '2026-12-01', amount: 50 },
  { date: '2026-12-02', amount: 20 },
  { date: '2026-12-01', amount: 30 }
];
```
Expected Output:
```js
[
  { date: '2026-12-01', total: 80, count: 2 },
  { date: '2026-12-02', total: 20, count: 1 }
]
```
Solution:
```js
const summaryByDate = Object.values(
  transactions.reduce((acc, { date, amount }) => {
    acc[date] ??= { date, total: 0, count: 0 };
    acc[date].total += amount;
    acc[date].count += 1;
    return acc;
  }, {})
);
```
Explanation:
* Build an intermediate lookup object keyed by date so lookups and updates stay \(O(1)\) per transaction (avoiding slow Array.find calls inside a loop).
* Initialize each bucket with { date, total: 0, count: 0 }, increment total and count, and unwrap the dictionary into the final array with Object.values().
* If you'd like to explore further, I can provide:
* Follow-up variations (e.g., nested object output for #5 or deduplicating tags in #7)Map vs. plain object trade-offs (such as prototype key collisions like constructor or toString)TypeScript type annotations for each reducer
* Let me know which angle would be most helpful.
