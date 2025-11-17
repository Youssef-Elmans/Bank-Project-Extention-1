This project is an Advanced Bank Management System that allows the user to manage customers and perform banking transactions.

Main Features

At the start, the program displays a main menu with seven options:

View Customers

Add a New Customer

Delete a Customer

Update Customer Information

Find/Search for a Customer

Transactions

Exit

Each option is selected by entering a number from 1 to 7.

Customer Information

Each customer has the following details:

Account Number

PIN Code

Customer Name

Phone Number

Balance

All customer data is stored in a .txt file.

Transactions Menu

When the user selects Transactions (Option 6), a new menu appears with four options:

Deposit

Withdraw

View All Balances

Return to Main Menu

Each option is selected by entering a number from 1 to 4.
After performing any action from options 1–3, the user presses Enter to return to the Transactions menu. Choosing option 4 returns to the main menu.

Deposit

The user is asked to enter the account number.

If the account number is incorrect, the program informs the user and asks again until a valid account is entered.

The user is then asked for the amount to deposit, which is added to the account balance.

Withdraw

The program checks if the account exists.

The user is asked for the amount to withdraw, which cannot exceed the account balance.

The amount is deducted from the account balance.

View All Balances

Displays the account number, customer name, and balance for all customers.

Also shows the total sum of all balances.

If no customers exist, the program informs the user that there are no registered customers.

How It Works

Selecting any option executes the corresponding action.

The user can return to the previous menu or main menu as explained above.

Choosing Exit (Option 7) closes the program.
