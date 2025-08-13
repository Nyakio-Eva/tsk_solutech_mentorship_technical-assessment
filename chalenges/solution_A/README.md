## 🧠 Section A: Logical Thinking & System Design

**Scenario:**  
You're building a system to track borrowed library books. Think through how you'd structure the data and design the system to handle scale and prevent errors.

---

### ✍️ Challenge Instructions

Answer the following questions **briefly and clearly**. Use bullet points or short sentences where helpful.

---

### 📚 1. Three pieces of data to store for each book:
- What key information would help identify and manage each book?
   * Unique ids for each book
   * ISBN numbers
   * Book titles and authors

---

### 🚫 2. How to prevent the same book from being borrowed twice:
- What logic or system check would you implement?
  * Ensure there is a boolean status attribute that shows true if the book is borrowed and false if the book is available.
  * Before the user borrows the book there has to be a status check.

---

### 📈 3. Scaling to 10,000 books and 1,000 users — what needs to change:
- What would you update in your design or infrastructure to handle this growth?
  * Efficient querying to optimize search performance through database indexing 
  * Caching for frequent books data access
  * Efficient pagination

---

### 🔄 4. Store book info and borrowing record together or separately — why?
- Share your reasoning for how you'd structure the data.
   * I would store them separately because i don't want to duplicate books information everytime a book is borrowed and sometimes i want to keep a record of books borrowed even after they are returned. 
   * It also comes to the aspect of separation of concerns where book info is static data and borrowing record is dynamic data hence each has its own functionality.

---

Take your time to think through each part. We're looking for clarity, logic, and practical design thinking. Good luck!
