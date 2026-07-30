# EXCEPTION-HANDLING – ATM-Banking-System

## Project Overview
This repository contains a Python implementation of an ATM Banking System designed to demonstrate robust object-oriented programming (OOP) principles and custom exception handling.

## Requirements Implemented
1. **`BankAccount` Class**: Manages account initialization, deposits, withdrawals, and balance inquiries.
2. **Methods**:
   - `deposit(amount)`: Adds funds to the account.
   - `withdraw(amount)`: Deducts funds from the account.
   - `check_balance()`: Displays the current balance.
3. **Exception Handling**:
   - Handles negative deposits (`ValueError`).
   - Handles invalid withdrawal amounts (`ValueError`).
   - Handles attempts to withdraw more than the available balance via a custom `InsufficientFundsError`.

