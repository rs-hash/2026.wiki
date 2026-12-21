
```js
const employees = [
  { id: 1, name: "Maya", department: "Engineering", salary: 140000, active: true },
  { id: 2, name: "Liam", department: "Engineering", salary: 165000, active: true },
  { id: 3, name: "Noah", department: "Engineering", salary: 165000, active: false },
  { id: 4, name: "Aria", department: "Sales", salary: 95000, active: true },
  { id: 5, name: "Zoe", department: "Sales", salary: 120000, active: true },
  { id: 6, name: "Eli", department: "HR", salary: 85000, active: false },
];
```

# Topic 8: Highest or lowest salary overall

## 1. Find the single highest-paid employee (first on tie).
Expected output: 
```js
{ id: 2, name: "Liam", department: "Engineering", salary: 165000, active: true }
```

SOLUTION
```js
function returnHighest(employees) {
    if(employees.length === 0) return null

    let highest = employees[0]

    for(const emp of employees){
        if(emp.salary > highest.salary){
            highest = emp
        }
    }
    return highest
}

```
## 2. Find the single lowest-paid employee.
Expected output: 
```js
{ id: 6, name: "Eli", department: "HR", salary: 85000, active: false }
```

SOLUTION
```js
function returnLowest(employees) {
    if(employees.length === 0) return null

    let lowest = employees[0]

    for(const emp of employees){
        if(emp.salary < lowest.salary){
            lowest = emp
        }
    }
    return lowest
}
```
## 3. Find both highest and lowest in one pass.
Expected output: 
```js
{ highest: { id: 2, name: "Liam", ... }, lowest: { id: 6, name: "Eli", ... } }
```

SOLUTION
```js
function findHighestAndLowest(employees) {
  if (employees.length === 0) {
    return { highest: null, lowest: null };
  }

  let highest = employees[0];
  let lowest = employees[0];

  for (const emp of employees) {
    if (emp.salary > highest.salary) {
      highest = emp;
    }
    if (emp.salary < lowest.salary) {
      lowest = emp;
    }
  }

  return { highest, lowest };
}

```
### 4. Return all employees tied for the highest salary.
Expected output: 
```js
[Liam (165000), Noah (165000)]
```

SOLUTION
```js
function findAllHighestPaid(employees) {
  if (employees.length === 0) return [];

  let maxSalary = employees[0].salary;
  let winners = [];

  for (const emp of employees) {
    if (emp.salary > maxSalary) {
      maxSalary = emp.salary;
      winners = [emp];
    } else if (emp.salary === maxSalary) {
      winners.push(emp);
    }
  }

  return winners;
}

```
### 5. Handle an empty input safely.
	Input: []
	Expected output: 
```js
{ highest: null, lowest: null }
```

SOLUTION
```js
function handleEmptyInput(employees){
  if(employees.length === 0) return {highest: null, lowest: null}
  let highest = employees[0]
  let lowest = employees[0]

  for(const emp of employees){
    if(emp.salary > highest.salary) highest = emp
    if(emp.salary < lowest.salary) lowest = emp
  }

  return { highest, lowest }
}
```
### 6. Find the salary spread (max - min).
Expected output: 
```js 
80000 (165000 - 85000)
```

```js
function findSalarySpread(employees) {
  if (employees.length === 0) return 0;

  let max = employees[0].salary;
  let min = employees[0].salary;

  for (const emp of employees) {
    if (emp.salary > max) max = emp.salary;
    if (emp.salary < min) min = emp.salary;
  }

  return max - min;
}

console.log(findSalarySpread(employees)); // 80000 (165000 - 85000)
console.log(findSalarySpread([]));        // 0


```
***

## Topic 9: Top N highest-paid employees (sort + slice)

1. Get the top 2 highest-paid employees without mutating employees.
* 	Input: (employees, 2)
* 	Expected output: 
```js

[Liam (165000), Noah (165000)]

```
2. Get the top 3 highest-paid employees with alphabetical tie-breaking (name ascending).
* 	Input: (employees, 3)
* 	Expected output: 
```js
[Liam (165000), Noah (165000), Maya (140000)]
```
3. Get only the names of the bottom 2 lowest-paid employees.
* 	Input: (employees, 2)
* 	Expected output: 
```js
["Eli", "Aria"]
```
4. Get the top N employees inside a specific department.
* 	Input: (employees, "Engineering", 2)
* 	Expected output: 
```js
[Liam (165000), Noah (165000)]
```
5. Handle n <= 0 and n > employees.length.
* 	Input: (employees, 0) and (employees, -1) and (employees, 20)
* 	Expected output: 
```js
[], [], and all 6 employees sorted descending
```

***

## Topic 10: Second-highest salary (overall and per department)

1. Find the second-highest distinct salary overall (ignoring ties at the top).
* 	Input: employees
* 	Expected output: 
```js
140000
```
2. Return all employees who earn the second-highest distinct salary.
* 	Input: employees
* 	Expected output: 
```js
[{ id: 1, name: "Maya", department: "Engineering", salary: 140000, active: true }]
```
3. Find the second-highest distinct salary when all salaries are identical.
* 	Input: [{ id: 1, salary: 100000 }, { id: 2, salary: 100000 }]
* 	Expected output: null
4. Find the second-highest distinct salary per department.
* 	Input: employees
* 	Expected output: 
```js
{ Engineering: 140000, Sales: 95000, HR: null }
```
5. Generalize to the K-th highest distinct salary overall.
* 	Input: (employees, 3)
* 	Expected output: 
```js
120000 (distinct order: 165000, 140000, 120000, 95000, 85000)
```

***

## Topic 11: Highest-paid employee in each department

1. Get the single highest-paid employee object per department (first on tie).
* 	Input: employees
* 	Expected output:
```js
{ Engineering: Liam (165000), Sales: Zoe (120000), HR: Eli (85000) }
```

2. Get all tied highest-paid employees per department.
* Input: employees
* Expected output: 
```js
{ Engineering: [Liam (165000), Noah (165000)], Sales: [Zoe (120000)], HR: [Eli (85000)] }
```
3. Get only the highest salary number per department.
* 	Input: employees
* 	Expected output: 
```js
{ Engineering: 165000, Sales: 120000, HR: 85000 }
```
4. Get the highest-paid active employee per department (skip inactive rows).
* 	Input: employees
* 	Expected output: 
```js
{ Engineering: Liam (165000), Sales: Zoe (120000), HR: null }
```

## Topic 12: Filter employees with salary above the average

1. Filter employees earning strictly above the company average (128333.33).
	* Input: employees
* 	Expected output: 
```js
[Maya (140000), Liam (165000), Noah (165000)]
```
2. Filter employees earning above their own department's average.
* 	Input: employees (averages: Eng 156666.67, Sales 107500, HR 85000)
* 	Expected output: 
```js
[Liam (165000), Noah (165000), Zoe (120000)]
```
3. Return each employee annotated with diffFromAvg.
* 	Input: 
```js
[{ id: 1, name: "A", salary: 100 }, { id: 2, name: "B", salary: 200 }]
```
* 	Expected output: 
```js
[{ id: 1, name: "A", salary: 100, diffFromAvg: -50 }, { id: 2, name: "B", salary: 200, diffFromAvg: 50 }]
```
4. Handle an empty array without producing NaN.
* 	Input: []
* 	Expected output: []

***

## Topic 13: Check if any or all satisfy a condition (some / every)

1. Check if any employee earns at least 160000.
* 	Input: (employees, 160000)
* 	Expected output: true
2. Check if all employees earn above 80000.
* 	Input: (employees, 80000)
* 	Expected output: true
3. Check if every department has at least one active employee (combining every + some).
* 	Input: employees
* 	Expected output: false (HR only has inactive Eli)
4. Check if none of the employees earn under 50000 (!some).
* 	Input: (employees, 50000)
* 	Expected output: true
5. Check behavior on an empty array for some vs every.
* 	Input: [] with predicate (e) => e.salary > 100000
* 	Expected output: some -> false, every -> true

***

## Topic 14: Find an object by id (find vs filter)

1. Find one employee by existing id.
* 	Input: (employees, 4)
* 	Expected output: 
```js
{ id: 4, name: "Aria", department: "Sales", salary: 95000, active: true }
```
2. Find one employee by missing id (find vs filter).
* 	Input: ```js(employees, 999)```
* 	Expected output: 
```js
find -> undefined, filter -> []
```
3. Find the array index of an employee by id (findIndex) and the last match (findLast).
*  	Input: 
```js
(employees, 6) and predicate e.salary === 165000
```
* 	Expected output: 
```js
findIndex -> 5, findLast -> { id: 3, name: "Noah", ... }
```
4. Batch-resolve an array of IDs in O(n + m) time using a Map (preserving ID order, skipping missing IDs).
* 	Input: ```js(employees, [5, 999, 1])```
* 	Expected output: 
```js
[Zoe (120000), Maya (140000)]
```
5. Find an employee by id inside a nested department structure.
* 	Input: 
```js
([{ dept: "Sales", members: [{ id: 4, name: "Aria" }] }], 4)
```
* 	Expected output: 
```js
{ id: 4, name: "Aria" }
```

***


