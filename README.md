# ATM Management System

A console/GUI-based banking simulation project designed to replicate real-world Automated Teller Machine (ATM) operations. This system provides a secure, reliable, and user-friendly interface for managing customer accounts and automating routine financial transactions.

---

## Table of Contents
* [Overview](#overview)
* [Core Modules](#core-modules)
* [System Workflow](#system-workflow)
* [Database Schema](#database-schema)
* [Setup & Installation](#setup--installation)
* [Future Enhancements](#future-enhancements)
* [License](#license)

---

## Overview

The **ATM Management System** eliminates the need for manual teller intervention in everyday banking tasks. By authenticating users via an ATM card number and PIN, the system ensures safe access to account services while maintaining an accurate audit trail of every transaction.

---

## Core Modules

1. **Authentication Module**
   * Validates user credentials (Card Number + 4-digit PIN).
   * Locks or restricts access after multiple failed login attempts.
2. **Transaction Module**
   * **Cash Withdrawal:** Verifies sufficient funds and daily withdrawal limits before dispensing cash.
   * **Cash Deposit:** Accepts deposits and immediately updates the account balance.
   * **Fund Transfer:** Transfers funds securely between registered accounts.
3. **Account Services Module**
   * **Balance Inquiry:** Displays real-time available account balance.
   * **Mini Statement:** Lists the last 5–10 transactions with timestamps and transaction types.
   * **PIN Change:** Allows authenticated users to update their security PIN.
4. **Admin Module**
   * Account creation, modification, and deactivation.
   * Monitoring ATM cash dispenser inventory and viewing system-wide transaction logs.

---

## System Workflow

1. **Card & PIN Verification** → User inserts/enters card details and PIN.
2. **Menu Selection** → System displays available banking operations.
3. **Validation & Execution** → Backend verifies account balance, limits, and rules.
4. **Ledger Update & Receipt** → Database records the transaction and generates a summary receipt.

---

## Database Schema

*(Customize table names to match your implementation)*

* **`users` / `accounts`:** `account_id`, `holder_name`, `card_number`, `pin_hash`, `balance`, `status`
* **`transactions`:** `transaction_id`, `account_id`, `type` (Deposit/Withdraw/Transfer), `amount`, `timestamp`

---

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/tondihaljyothi-spec/ATM-management-system.git](https://github.com/tondihaljyothi-spec/ATM-management-system.git)
   cd ATM-management-system
