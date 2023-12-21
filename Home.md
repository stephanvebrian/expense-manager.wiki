## Description

expense-manager is *not-a-real*-project that i or we develop with the purpose of learning golang while building microservices with mono-repo manner,

if you see in the repository there will be structure like this:
- common : will as a shared resource that can be accessed and utilized by multiple services
- account-service : responsible for authentication, managing user data
- transaction-service : responsible for showing transactions data by filter, transaction detail
- ..
- ..

## Design
since this is a backend application, we need some kind of base `guideline` / `design` we need to follow, we've decided to follow this design feature due to its simpleness, with its following base feature:
- Home Page
  - show user first name
  - show balance (total balance, income, expense)
  - show all transactions grouping by its category
- Transactions Page (view all transactions)
  - ...
  - ...
- Add New Expenses
  - save expense data, select category (dropdown), input note (freetext), input datetime
- Settings
  - ..


![image](https://github.com/stephanvebrian/expense-manager/assets/42696375/cde0fae2-cb52-4a87-8668-71b079c20c77)
