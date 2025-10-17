# TEST 1: Multiple Choice Questions
**Duration: 30 minutes**

## Instructions
- Choose the best answer for each question
- Only one answer is correct per question
- No use of external resources allowed
- Submit your answers at the end

---

## Question 1 (HTML & CSS)
What is the correct way to create a responsive grid layout using CSS Grid that displays 3 columns on desktop, 2 on tablet, and 1 on mobile?

A) ```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
@media (max-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 480px) {
  .grid { grid-template-columns: 1fr; }
}
```

B) ```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}
```

C) ```css
.grid {
  display: flex;
  flex-wrap: wrap;
}
.grid-item {
  flex: 1 1 calc(33.333% - 20px);
}
```

D) ```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-auto-rows: auto;
}
```

**Answer: A**
**Explanation:** Option A correctly uses CSS Grid with media queries to explicitly control the number of columns at different breakpoints.

---

## Question 2 (HTML & CSS)
Which HTML structure follows semantic HTML5 best practices for a blog article?

A) ```html
<div class="article">
  <div class="header">
    <h1>Article Title</h1>
    <div class="meta">Published on Jan 1, 2024</div>
  </div>
  <div class="content">Article content...</div>
</div>
```

B) ```html
<article>
  <header>
    <h1>Article Title</h1>
    <time datetime="2024-01-01">Published on Jan 1, 2024</time>
  </header>
  <section>Article content...</section>
</article>
```

C) ```html
<section>
  <h1>Article Title</h1>
  <p class="date">Published on Jan 1, 2024</p>
  <div>Article content...</div>
</section>
```

D) ```html
<main>
  <h1>Article Title</h1>
  <span>Published on Jan 1, 2024</span>
  <p>Article content...</p>
</main>
```

**Answer: B**
**Explanation:** Option B uses proper semantic HTML5 elements: `<article>` for the content, `<header>` for the article header, and `<time>` with datetime attribute for proper date markup.

---

## Question 3 (JavaScript)
What will be the output of the following code?

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.reject(2);
const promise3 = Promise.resolve(3);

Promise.allSettled([promise1, promise2, promise3])
  .then(results => {
    console.log(results.length);
    console.log(results[1].status);
  });
```

A) ```
2
fulfilled
```

B) ```
3
rejected
```

C) ```
1
rejected
```

D) Error is thrown

**Answer: B**
**Explanation:** `Promise.allSettled()` waits for all promises to settle and returns an array with results for all promises. It returns 3 results, and the second promise (index 1) has status "rejected".

---

## Question 4 (JavaScript)
Which of the following correctly demonstrates proper use of async/await with error handling?

A) ```javascript
async function fetchData() {
  const response = await fetch('/api/data');
  const data = await response.json();
  return data;
}
```

B) ```javascript
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    if (!response.ok) throw new Error('Network error');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}
```

C) ```javascript
function fetchData() {
  return fetch('/api/data')
    .then(response => response.json())
    .catch(error => console.log(error));
}
```

D) ```javascript
async function fetchData() {
  const response = fetch('/api/data');
  return response.json();
}
```

**Answer: B**
**Explanation:** Option B correctly uses try-catch for error handling, checks response status, and properly awaits both the fetch and json parsing operations.

---

## Question 5 (PHP & Laravel)
In Laravel, what is the correct way to create a middleware that checks if the user has a specific permission?

A) ```php
class CheckPermission {
    public function handle($request, Closure $next, $permission) {
        if (auth()->user()->hasPermission($permission)) {
            return $next($request);
        }
        abort(403);
    }
}
```

B) ```php
class CheckPermission {
    public function handle($request, Closure $next, $permission) {
        if (!auth()->check() || !auth()->user()->can($permission)) {
            return redirect()->route('login');
        }
        return $next($request);
    }
}
```

C) ```php
class CheckPermission {
    public function handle($request, Closure $next, $permission) {
        if (!auth()->check() || !auth()->user()->can($permission)) {
            abort(403, 'Unauthorized');
        }
        return $next($request);
    }
}
```

D) ```php
class CheckPermission extends Middleware {
    public function handle($request, Closure $next, $permission) {
        auth()->user()->hasPermission($permission) ? $next($request) : abort(403);
    }
}
```

**Answer: C**
**Explanation:** Option C correctly checks authentication first, then authorization using Laravel's built-in `can()` method, and returns appropriate HTTP 403 status for unauthorized access.

---

## Question 6 (PHP & Laravel)
What is the correct way to define a one-to-many relationship in Laravel Eloquent where one Category has many Products?

A) ```php
// Category Model
public function products() {
    return $this->hasMany(Product::class);
}

// Product Model  
public function category() {
    return $this->belongsTo(Category::class);
}
```

B) ```php
// Category Model
public function products() {
    return $this->belongsToMany(Product::class);
}

// Product Model
public function categories() {
    return $this->belongsToMany(Category::class);
}
```

C) ```php
// Category Model
public function product() {
    return $this->hasOne(Product::class);
}

// Product Model
public function category() {
    return $this->belongsTo(Category::class);
}
```

D) ```php
// Category Model
public function products() {
    return $this->hasMany('App\Product', 'category_id', 'id');
}

// Product Model
public function category() {
    return $this->hasOne(Category::class);
}
```

**Answer: A**
**Explanation:** Option A correctly defines a one-to-many relationship using `hasMany()` on the parent model (Category) and `belongsTo()` on the child model (Product).

---

## Question 7 (PHP & Laravel)
Which Laravel feature should be used to automatically validate incoming requests before they reach the controller?

A) Middleware validation
B) Model validation
C) Form Request validation
D) Route validation

**Answer: C**
**Explanation:** Form Request validation is Laravel's preferred method for handling validation logic, keeping it separate from controllers and providing automatic redirect on validation failure.

---

## Question 8 (Database)
Given the following tables, what SQL query will return all customers with their total order amounts, including customers who have never placed an order?

Tables:
- customers (id, name, email)
- orders (id, customer_id, total_amount, created_at)

A) ```sql
SELECT c.name, SUM(o.total_amount) as total_orders
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;
```

B) ```sql
SELECT c.name, COALESCE(SUM(o.total_amount), 0) as total_orders
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;
```

C) ```sql
SELECT c.name, SUM(o.total_amount) as total_orders
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id
GROUP BY c.name;
```

D) ```sql
SELECT c.name, o.total_amount
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id
ORDER BY c.name;
```

**Answer: B**
**Explanation:** LEFT JOIN ensures all customers are included, and COALESCE handles NULL values for customers with no orders, setting their total to 0.

---

## Question 9 (Database)
Which statement about database indexing is correct?

A) Indexes always improve query performance and should be added to every column
B) Indexes improve SELECT performance but can slow down INSERT, UPDATE, and DELETE operations
C) Indexes only work with PRIMARY KEY columns
D) Indexes consume no additional storage space

**Answer: B**
**Explanation:** Indexes speed up read operations but require maintenance during write operations, creating a trade-off between read and write performance.

---

## Question 10 (Web Security)
Which of the following best describes protection against CSRF attacks in a web application?

A) Validating user input to prevent SQL injection
B) Using HTTPS for all communications
C) Implementing CAPTCHA on all forms
D) Using CSRF tokens that are validated on form submission

**Answer: D**
**Explanation:** CSRF tokens are the primary defense against Cross-Site Request Forgery attacks, ensuring that form submissions come from the legitimate user session.

---

## Answer Key
1. A - CSS Grid with media queries
2. B - Semantic HTML5 structure
3. B - Promise.allSettled behavior
4. B - Proper async/await with error handling
5. C - Laravel middleware with authentication check
6. A - One-to-many relationship definition
7. C - Form Request validation
8. B - LEFT JOIN with COALESCE
9. B - Index performance trade-offs
10. D - CSRF token protection

## Scoring
- 8-10 correct: Excellent
- 6-7 correct: Good
- 4-5 correct: Average
- Below 4: Needs improvement
