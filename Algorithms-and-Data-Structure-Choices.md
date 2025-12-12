# Algorithms & Data Structures

This project required choosing appropriate data structures for storing contacts and comparing algorithmic efficiency using Big O notation.

## 1. Alternative Data Structure Options

### Option A: Unsorted List
- Searching: O(n)
- Insertion: O(1) (append)
- Deletion: O(n)
- Simple to implement, but slow for lookups.

### Option B: Sorted List + Binary Search
- Searching: O(log n)
- Insertion: O(n) because elements must shift.
- Deletion: O(n)
- More efficient search but harder to maintain sorted order.

### Option C: Dictionary (Hash Map) – Chosen Solution
- Insert: O(1) average
- Search: O(1) average
- Delete: O(1) average
- Listing contacts alphabetically requires sorting: O(n log n)

## 2. Why the Dictionary Was Chosen
A contacts app requires quick lookup by name. The dictionary provides:
- Fast access time
- Simple implementation
- Clear alignment with user needs
- Efficient handling of typical operations (add, search, delete)

## 3. Algorithms Used
- **Dictionary hashing** for O(1) access
- **Python's built-in sort** (Timsort, O(n log n)) for sorted contact listing

This choice provides the best balance of performance, simplicity, and readability.
