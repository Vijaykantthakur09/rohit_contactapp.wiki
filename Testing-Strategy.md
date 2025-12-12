# Testing Strategy

Testing is a key requirement of the COM5013 coursework. The project includes unit tests that validate core functionalities and edge cases.

## 1. What Was Tested?

### Contact Class
- Correct attribute creation (name, phone, email)
- String representation formatting

### ContactBook Class
- Adding contacts
- Retrieving existing contacts
- Retrieving missing contacts
- Deleting contacts
- Listing contacts alphabetically
- Handling empty data sets

## 2. Edge Cases
- Viewing a non-existent contact
- Deleting a non-existent contact
- Listing contacts when the structure is empty

## 3. Automated Tests
All tests are included in `tests.py` and can be run using:
