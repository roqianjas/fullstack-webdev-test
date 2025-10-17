# TEST 1: Multiple Choice Questions
**Duration: 30 minutes**

## Instructions
- Choose the best answer for each question
- Only one answer is correct per question
- No use of external resources allowed
- Submit your answers at the end

---

## Question 1 (HTML & CSS)
What is the main difference between CSS Grid and CSS Flexbox?

A) Grid is one-dimensional while Flexbox is two-dimensional
B) Flexbox is one-dimensional while Grid is two-dimensional
C) Grid only works with block elements while Flexbox works with inline elements
D) There is no significant difference between them

**Answer: B**
**Explanation:** Flexbox is designed for one-dimensional layouts (either row or column), while CSS Grid is designed for two-dimensional layouts (both rows and columns simultaneously).

---

## Question 2 (HTML & CSS)
What is the primary purpose of semantic HTML elements?

A) To make websites load faster
B) To provide meaningful structure and improve accessibility for screen readers and search engines
C) To reduce the amount of CSS needed
D) To make HTML code shorter

**Answer: B**
**Explanation:** Semantic HTML elements like `<article>`, `<header>`, `<nav>` provide meaning to the content structure, which helps screen readers, search engines, and other tools understand the content better.

---

## Question 3 (JavaScript)
What is the main difference between `Promise.all()` and `Promise.allSettled()`?

A) Promise.all() waits for all promises while Promise.allSettled() waits for the first one
B) Promise.all() fails fast if any promise rejects, while Promise.allSettled() waits for all promises regardless of their outcome
C) Promise.allSettled() is faster than Promise.all()
D) There is no difference between them

**Answer: B**
**Explanation:** `Promise.all()` rejects immediately when any input promise rejects, while `Promise.allSettled()` waits for all promises to settle (either fulfill or reject) and returns the results of all of them.

---

## Question 4 (JavaScript)
What is the purpose of the `async/await` syntax in JavaScript?

A) To make JavaScript code run faster
B) To handle asynchronous operations in a more synchronous-looking way
C) To create multiple threads in JavaScript
D) To prevent memory leaks

**Answer: B**
**Explanation:** `async/await` provides a cleaner syntax for handling asynchronous operations, making asynchronous code look and behave more like synchronous code, which improves readability and error handling.

---

## Question 5 (PHP & Laravel)
What is the primary purpose of middleware in Laravel?

A) To store data in the database
B) To filter HTTP requests entering your application
C) To generate HTML views
D) To handle file uploads

**Answer: B**
**Explanation:** Middleware provides a convenient mechanism for filtering HTTP requests entering your application. Common uses include authentication, CORS, logging, and request modification.

---

## Question 6 (PHP & Laravel)
What is the difference between `hasMany` and `belongsToMany` relationships in Laravel Eloquent?

A) hasMany is for one-to-many relationships, belongsToMany is for many-to-many relationships
B) hasMany is for many-to-many relationships, belongsToMany is for one-to-many relationships
C) They are the same, just different names
D) hasMany is faster than belongsToMany

**Answer: A**
**Explanation:** `hasMany` defines a one-to-many relationship (one parent can have many children), while `belongsToMany` defines a many-to-many relationship (requires a pivot table to connect the two models).

---

## Question 7 (PHP & Laravel)
What is the main advantage of using Laravel's Form Request validation over controller validation?

A) Form Request validation is faster
B) It separates validation logic from controllers and provides automatic error handling
C) Form Request validation uses less memory
D) It can only be used with AJAX requests

**Answer: B**
**Explanation:** Form Request validation keeps validation logic separate from controllers, making code cleaner and more maintainable. It also provides automatic redirect with errors if validation fails.

---

## Question 8 (Database)
What is the main difference between INNER JOIN and LEFT JOIN in SQL?

A) INNER JOIN is faster than LEFT JOIN
B) LEFT JOIN returns all records from the left table even if there's no match in the right table, while INNER JOIN only returns matching records
C) INNER JOIN can join more than two tables while LEFT JOIN cannot
D) There is no difference between them

**Answer: B**
**Explanation:** LEFT JOIN returns all records from the left table and matching records from the right table (NULL if no match), while INNER JOIN only returns records that have matching values in both tables.

---

## Question 9 (Database)
What is database normalization and why is it important?

A) A process to make databases faster by removing all relationships
B) A process to organize data to reduce redundancy and improve data integrity
C) A method to encrypt database data
D) A way to backup database data

**Answer: B**
**Explanation:** Database normalization is the process of organizing data in a database to reduce redundancy and dependency, which improves data integrity and reduces storage space while eliminating data anomalies.

---

## Question 10 (Web Security)
What is the main difference between authentication and authorization in web applications?

A) Authentication verifies who the user is, while authorization determines what the user can do
B) Authorization verifies who the user is, while authentication determines what the user can do
C) They are the same thing
D) Authentication is for frontend, authorization is for backend

**Answer: A**
**Explanation:** Authentication is the process of verifying the identity of a user (who they are), while authorization is the process of determining what actions or resources the authenticated user has permission to access (what they can do).

---

## Answer Key
1. B - CSS Grid vs Flexbox concepts
2. B - Purpose of semantic HTML
3. B - Promise.all() vs Promise.allSettled() differences
4. B - Purpose of async/await syntax
5. B - Laravel middleware purpose
6. A - Eloquent relationship types
7. B - Form Request validation advantages
8. B - SQL JOIN differences
9. B - Database normalization concepts
10. A - Authentication vs Authorization differences

## Scoring
- 8-10 correct: Excellent
- 6-7 correct: Good
- 4-5 correct: Average
- Below 4: Needs improvement
