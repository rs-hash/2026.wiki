## slice
> 1. slice() returns a shallow copy of a portion of an array into a new array.
> 2. **start (optional).** Zero-based index at which to begin extraction (inclusive). Defaults to 0
> 3. **end (optional)**. Zero-based index before which to end extraction (exclusive). If omitted, extracts through the end of the array.
> 4. **Negative indice**s. Count backward from the end of the array (e.g., -1 refers to the last element).

<img width="1610" height="600" alt="image" src="https://github.com/user-attachments/assets/e610755f-904b-4fa4-b5e4-007c6a27fc57" />

## Object.entries()
<img width="1652" height="666" alt="image" src="https://github.com/user-attachments/assets/c6712dc5-8563-492a-a696-7e3b1b595a7e" />

## Object.fromEntries(iterable)

> 1. Converting an Array to an Object
<img width="1548" height="880" alt="image" src="https://github.com/user-attachments/assets/8016d618-6d80-49bc-b600-d1d8ec680528" />

> 2. Converting a Map to an Object
<img width="1604" height="846" alt="image" src="https://github.com/user-attachments/assets/05882908-851c-4446-9c89-e594e9dab095" />

> 3. Transforming an Existing Object
<img width="1514" height="830" alt="image" src="https://github.com/user-attachments/assets/21e18b42-a18f-4c74-bca9-2f4ffc77a8ec" />

> 4. Parsing URL Query Strings
<img width="1642" height="728" alt="image" src="https://github.com/user-attachments/assets/4a246602-0ae1-4dd5-a01b-a436bfa8c5ee" />


# 1. Group / aggregate

Bucket items by a key, then compute something per bucket.
1. Group by department, then min/max/avg salary
1. Count occurrences of each word or category
1. Total order amount per user
1. Group by month from a date field
1. Most frequent element (mode)
1. Tool: reduce into an object or Map, or Object.groupBy.

