## My Approach ##
### User Story broken down:
Client has an account:  
```my_account = Account.new```

Client can make deposits:  
```my_account.deposit(amount, date (_optional_))```  
_In real life this date would be today but for this particular problem we need to be able to set it_

Client can make withdrawals:  
```my_account.withdraw(amount, date (optional))```

Client can print statement:  
```my_account.print_statement```  
_no limit on dates needed for the requirements but in real life safeguards likely needed to prevent dates being fraudulently assigned (eg future dates)_

### Ideas for Structure
Account Class is responsible for keeping track of account activity and balance.

Class | Account
-|-
Properties | Balance, account_activity (array of transactions)
Methods | print_statement, withdraw, deposit

Print_statement would access account_activity array and print in reverse order

Deposit class? Would have attributes amount and date.  
Withdrawal class? Would have attributes amount and date.  
Same attributes for 2 different classes. Perhaps a Transaction class? Attributes amount, date and type.

Class | Transaction
-|-
Properties | Amount, Date, Type
Methods | ~~is_withdrawal?~~ is_deposit?

Hit a problem with printing the balance for each transaction. I have a few options:
- Store the balance in with the transaction:
  - pro: easy to retrieve for printing
  - con: encapsulation? Does the transaction class need to know the account balance?
- Make the balance an array which stores the updated balance after each transaction. (ie number of transactions in transaction array would equal number of balance figures in balance array):
  - pro: easy to retrieve for printing
  - cons:
    - lots of balances stored in array when value could just be calculated on the fly?
    - possible risk of balances becoming out of sync with transactions?
- Calculate balance when printing, transaction at a time, by doing previous balance +/- amount (depending on transaction type)
  - pro: perhaps a more accurate way of doing it?
  - con: makes the printing method more hefty?

Which one is best? Speed? Probably not too big a factor at this scale. Encapsulation? Code style is important. Readability and adaptability needs to be good. Will try the last one because it feels more secure.

## After initial self assessment ##

ToDo: Refactor out statement class. Calculate balances here. Consider using hash?

Class | Statement
-|-
Properties | all_transactions
Actions | display, prepare_headers, prepare_transaction_row, format_date

This took a lot of reformatting, but I feel I have got there in the end. The only bit I'm unsure about is the prepare_transaction_row method, which I think there may be a nicer way to go about. Perhaps converting each transaction into an array and using .join(" || "), or using a hash somehow?