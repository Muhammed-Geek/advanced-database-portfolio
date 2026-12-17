# advanced-database-portfolio
This repository focuses on the design of a relational database for a Bank / Fintech Platform that manages core banking operations.

# FintechBank — Database Design & Implementation

Case Study: Bank / Fintech Platform
Database: Microsoft SQL Server 2016+ (`FintechBank`)
Author: Adebakin Abdul-fattah Muhammed
Course: MIT 8103

## 1. Project Overview

A relational database for a banking/fintech platform that manages:

- Customers — KYC-verified individuals
- Accounts — savings, checking, wallet
- Transactions — immutable ledger
- Transfers — fund movements between accounts
- Deposits and Withdrawals — money in/out
- Audit — reconstruct any balance from the ledger

Core operations:

1. Transfer funds (atomic)
2. Reverse failed transactions (compensating entries, no deletions)
3. Audit account balances (ledger reconciliation)


## 2. Repository Structure

FintechBank/
├── README.md
├── sql/
│   ├── 01_schema.sql          -- database, tables, constraints, indexes
│   ├── 02_seed_data.sql       -- 50+ rows per table
│   ├── 03_queries.sql         -- core operations + audit queries
│   ├── 04_transactions.sql    -- commit, rollback, isolation, concurrency
│   └── 05_distributed.sql     -- replication, failover, sharding examples
├── docs/
│   ├── Portfolio1_Design.md   -- ER, schema, normalisation
│   ├── Portfolio2_Optimise.md -- queries, plans, indexing
│   ├── Portfolio3_Transactions.md
│   ├── Portfolio4_NoSQL.md
│   └── Portfolio5_Distributed.md
├── screenshots/
│   ├── 01_commit.png
│   ├── 02_rollback.png
│   ├── 03_isolation_dirty_read.png
│   ├── 04_lost_update.png
│   ├── 05_deadlock_1205.png
│   └── ...
└── nosql/
    └── mongo_examples.js

## 3. Schema Summary

| Table | PK | Rows (seed) |
|---|---|---|
| `Customer` | `customer_id` | 50 |
| `Account` | `account_id` | 60 |
| `[Transaction]` | `transaction_id` | 200 |
| `Transfer` | `transfer_id` | 50 |
| `Deposit` | `deposit_id` | 50 |
| `Withdrawal` | `withdrawal_id` | 50 |

Design highlights:

- `[Transaction]` is the immutable ledger — rows are never deleted
- Reversals insert a new `REVERSAL` row pointing to the original via `related_txn_id`
- `Account.balance` is a materialised cache; ledger is the source of truth
- `ON DELETE NO ACTION` everywhere — preserves audit trail
- Normalised to 3NF/BCNF (one documented denormalisation: `Account.balance`)

## 4. Quick Start

1 Create database

2 Load seed data

3 Run queries

4 Verify
SELECT 'Customer' AS tbl, COUNT(*) FROM dbo.Customer
UNION ALL SELECT 'Account', COUNT(*) FROM dbo.Account
UNION ALL SELECT 'Transaction', COUNT(*) FROM dbo.[Transaction]
UNION ALL SELECT 'Transfer', COUNT(*) FROM dbo.Transfer
UNION ALL SELECT 'Deposit', COUNT(*) FROM dbo.Deposit
UNION ALL SELECT 'Withdrawal', COUNT(*) FROM dbo.Withdrawal;

Expected: `50 / 60 / 200 / 50 / 50 / 50`.

## 5. Indexing Strategy

| Index | Purpose |
|---|---|
| `pk_transaction` (clustered) | PK lookups (reversal, status update) |
| `ix_transaction_account_id` | Account-scoped queries |
| `ix_transaction_account_created` | Audit + customer history (order by time) |
| `ix_transaction_related` (filtered) | Reversal tracing |
| `ix_transaction_problem` (filtered) | Failed/reversed dashboard |
| `ix_account_customer` | FK index |
| `ix_transfer_from/to` | FK indexes |
| `ix_deposit_account` / `ix_withdrawal_account` | FK indexes |

Key insight: `ix_transaction_account_created (account_id, created_at DESC)` serves both `WHERE account_id = ?` and `ORDER BY created_at DESC` — no sort node.

## 6. Transaction / Concurrency Evidence

| Scenario | Mechanism | Result |
|---|---|---|
| Normal transfer | `BEGIN/COMMIT` | Both balances updated |
| Insufficient funds | `ROLLBACK` | Balance unchanged |
| Mid-txn failure | `TRY/CATCH + ROLLBACK` | No partial write |
| Dirty read | `READ UNCOMMITTED` | Sees uncommitted value |
| Dirty read prevented | `READ COMMITTED` | Blocks |
| Non-repeatable read prevented | `REPEATABLE READ` | Blocks on update |
| Phantom prevented | `SERIALIZABLE` | Blocks on insert |
| Reader not blocked | `SNAPSHOT` | Instant old value |
| Lost update | No locking | Wrong balance |
| Lost update prevented | `UPDLOCK, HOLDLOCK` | Correct balance |
| Optimistic conflict | `ROWVERSION` | `@@ROWCOUNT = 0` |
| Deadlock | Circular lock order | Error 1205 |
| Deadlock retry | `TRY/CATCH` loop | Eventually commits |

See `docs/Portfolio3_Transactions.md` and `sql/04_transactions.sql`.

## 7. NoSQL Companion Model

Document store (MongoDB) for the same case study:

- `accounts` collection — customer + balance + recent transactions (embedded)
- `transactions` collection — full immutable ledger
- `transfers` collection — transfer headers
- Multi-doc ACID via sessions (MongoDB 4.0+)
- Partial indexes mirror filtered indexes from SQL

## 8. Distributed / Cloud Setup

Azure SQL Database Hyperscale for the production deployment:

- Up to 100 TB, 99.995% SLA (zone-redundant)
- HA: synchronous replicas across availability zones (RPO = 0)
- DR: async active geo-replication to secondary region
- Failover group: manual policy, listener endpoint
- Sharding: deferred; if needed, range shard on `account_id` with saga for cross-shard transfers


## 9. Deliverables Checklist

| Portfolio | Deliverable | Location |
|---|---|---|
| 1 | ER diagram, schema, normalisation | `docs/Portfolio1_Design.md` |
| 2 | SQL queries, plans, indexing | `docs/Portfolio2_Optimise.md`, `sql/03_queries.sql` |
| 3 | Commit/rollback/isolation/concurrency | `docs/Portfolio3_Transactions.md`, `sql/04_transactions.sql` |
| 4 | NoSQL model + implementation | `docs/Portfolio4_NoSQL.md`, `nosql/` |
| 5 | Distributed/cloud setup | `docs/Portfolio5_Distributed.md`, `sql/05_distributed.sql` |
| — | Screenshots | `screenshots/` |


## 10. Known Issues / Notes

- SQL Server has no `ENUM` type — enforced via `CHECK` constraints
- `TRANSACTION` is a reserved word — table named `[Transaction]` (bracketed)
- `ON UPDATE CASCADE` not allowed on self-referencing FK (`fk_transaction_related`) — set to `NO ACTION`
- Two FKs to the same parent (`Transfer.from_account_id`, `Transfer.to_account_id`) cannot both `ON UPDATE CASCADE` — both set to `NO ACTION`
- Seed data is 50–200 rows; execution plans on this small set may show scans where production (250M rows) would show seeks

## 11. Requirements

- Microsoft SQL Server 2016 or later
- SQL Server Management Studio (SSMS) or `sqlcmd`
- (Optional) MongoDB 4.0+ for NoSQL companion
- (Optional) Azure CLI for cloud deployment scripts

## 12. Reset Database

USE FintechBank;
DELETE FROM dbo.Transfer;
DELETE FROM dbo.Deposit;
DELETE FROM dbo.Withdrawal;
DELETE FROM dbo.[Transaction];
DELETE FROM dbo.Account;
DELETE FROM dbo.Customer;

DBCC CHECKIDENT ('dbo.Transfer',     RESEED, 0);
DBCC CHECKIDENT ('dbo.Deposit',      RESEED, 0);
DBCC CHECKIDENT ('dbo.Withdrawal',   RESEED, 0);
DBCC CHECKIDENT ('dbo.[Transaction]',RESEED, 0);
DBCC CHECKIDENT ('dbo.Account',      RESEED, 0);
DBCC CHECKIDENT ('dbo.Customer',     RESEED, 0);

Or drop and recreate:

ALTER DATABASE FintechBank SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE FintechBank;

## 13. References

- Microsoft Docs — Azure SQL Database Hyperscale
- Microsoft Docs — Transaction Locking and Row Versioning
- MongoDB Docs — Transactions and Sessions
- Elmasri & Navathe — Fundamentals of Database Systems (normalisation)
