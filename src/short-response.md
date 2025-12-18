# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Notification` and an `EmailNotification` have an inheritance relationship because "an email notification is a type of notification". Meanwhile a library and a book have a composition relationship because "a library has many books".

1. A `House` class and a `Room` class
2. A `Bicycle` class and a `Vehicle` class
3. A `School` class and a `Teacher` class
4. A `Penguin` class and a `Bird` class
5. A `Order` class and an `OrderItem` class
6. A `CheckingAccount` class and a `BankAccount` class

### Response 1

1. This is composition becaause a house can have many rooms. A room is not a type of house, and a house is not a type of room, rooms are not exclusive to houses
2. This is inheritence because a bicylce is a type of vehicle.
3. This is composition because a school has teachers, teachers are not a type of school, and teachers are not exclusive to schools
4. This is inheritence because a penguin is a type of bird
5. This is composition because an order has order items
6. This would be inheritence because a checking account is a specific type of bank account.

---

## Question 2

When designing a class, you must decide which properties should be **public** and which should be **private**.

a) What is the purpose of making a property private?

b) In the `Library` class from Problem 2, the `books` and `checkedOut` arrays are private while the `name` property is public. Explain why this design choice makes sense. What could go wrong if `books` and `checkedOut` were public?

### Response 2

a) Making a property private protects the internal ata so it cant be changed directly from outside the class. This helps to prevent bugs.

b) The `books` and  `checkOut` arrays are private to prevent any outside code from mutating books incorrectly. If these properties were public someone could delete books or change the librarys data 

---

## Question 3

The following `BankAccount` class does **NOT** demonstrate good encapsulation. Review the code and answer the questions below.

```js
class BankAccount {
  constructor(ownerName, initialBalance) {
    this.ownerName = ownerName;
    this.balance = initialBalance;
    this.transactions = [];
  }

  deposit(amount) {
    this.balance += amount;
    this.transactions.push({ type: 'deposit', amount });
  }

  withdraw(amount) {
    this.balance -= amount;
    this.transactions.push({ type: 'withdrawal', amount });
  }
}

// Example usage that demonstrates the problem:
const account = new BankAccount("Alice", 1000);
account.balance = 1000000;  // Uh oh! Anyone can modify the balance directly
account.transactions = [];   // Uh oh! Transaction history can be erased
```

a) Identify which properties should be made private and explain why.

b) Rewrite the `BankAccount` class with proper encapsulation. Include:
   - Private properties where appropriate
   - Getter methods to access private data
   - Any necessary modifications to existing methods

c) Explain why the `withdraw` method in the original code has a logic flaw, and fix it in your rewritten class.

### Response 3

a) The `balance` and `transaction` properties should be private. Because allowing access to them lets anyone mutate the balance or transactions, it makes the data untrustworthy.

b) Your rewritten class...

```js
class BankAccount {
  #balance
  #transactions

  constructor(ownerName, initialBalance){
    this.ownerName = ownerName
    this.#balance = initialBalance
    this.#transactions = []
  }

  getBalance() {
    return this.#balance
  }

  getTransactions() {
    return [...this.#transactions]
  }

  deposit(amount) {
    this.#balance += amount
    this.#transactions.push({type: 'deposit', amount})
  }

  withdraw() {
    if (amount <= 0 || amount > this.#balance) returnss
    this.#balance -= amount
    this.#transactions.push({type: 'withdrawal', amount})
  }
}
```

c) The original `withdraw` method allows you to overdraw the account, the fixed veersion checks that the withdrawal amount does not go over the balance efore subtraacting it 
