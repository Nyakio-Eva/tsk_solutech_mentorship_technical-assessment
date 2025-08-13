## 💻 Section B: Problem Solving Task

**Challenge:**  
Write pseudocode or  code in Laravel (PHP) or JavaScript/TypeScript (Next.js programming language for the following challenge:
Given a list of services with ratings, return the top 3 in descending order.

### Example Input:
```json
[
  { "name": "Tutoring", "rating": 4.6 },
  { "name": "Food Delivery", "rating": 4.9 },
  { "name": "Tech Support", "rating": 4.3 },
  { "name": "Child Care", "rating": 4.8 }
]
```

### Expected Output:
```json
[
  { "name": "Food Delivery", "rating": 4.9 },
  { "name": "Child Care", "rating": 4.8 },
  { "name": "Tutoring", "rating": 4.6 }
]
```
### Pseudocode
ALGORITHM ReturnTop3Services

INPUT= services (list of service objects with name and rating)
OUTPUT= top3Services (list of top 3 services in descending order by rating)

BEGIN
     1: Sort the services by rating in descending order
        sortedServices = SORT services BY rating DESCENDING
    
     2: Get the first 3 services from sorted list
        top3Services = TAKE first 3 items FROM sortedServices
    
    3: Return the result
    RETURN top3Services
END