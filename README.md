# Bank Account Management System

A small Python project that models savings and current accounts using object-oriented programming.

## Features
- Create savings and current accounts
- Deposit and withdraw money, with input and balance checks
- Calculate interest for savings accounts
- Search for an account by account number
- View the details of all accounts

## OOP concepts used

| Concept | Where it appears |
|---|---|
| Abstraction | `Account` is an abstract class with an abstract `calculate_interest()` method |
| Encapsulation | The balance is private and read through `get_balance()` |
| Inheritance | `SavingsAccount` and `CurrentAccount` extend `Account` |
| Polymorphism | Each account type has its own `calculate_interest()` and `display_details()` |

## Class structure
```text
Account (abstract)
├── SavingsAccount   # adds interest_rate
└── CurrentAccount   # adds overdraft_limit
```

## Usage
Requires Python 3 and no external libraries. Save the code as `bank.py`, then:

```python
from bank import *

accounts = []
create_savings_account(accounts, "SA001", "Asha", 10000, 4)
create_current_account(accounts, "CA001", "Ravi", 25000, 5000)

account = search_account(accounts, "SA001")
print(account.deposit(2000))
print(account.withdraw(500))
print(account.calculate_interest())  # 460.0
print(get_all_accounts(accounts))
```

## Current limitations
- The overdraft limit is stored and displayed, but withdrawals cannot yet go below zero.
- Duplicate account numbers are not checked.
- Data is held in memory and is lost when the program ends.

## Future improvements
- Apply the overdraft limit to current account withdrawals
- Reject duplicate account numbers
- Save accounts to a file or database
- Add unit tests
