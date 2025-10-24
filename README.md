# seavault_bank_DB

"The bank that sails with you"

Scenario Sync Works? Why
Same port where went offline ✅ Internet restored
Different port / new country ✅ Uses global HTTPS API
Satellite Wi-Fi mid-ocean ✅ (if stable) Cloud endpoint reachable
No internet ❌ Transactions stay in local queue

High-level goals for SeaVault multi-region

deploying backend replicas across EU / Asia / US is a powerful step for SeaVault
Fast reads from nearest region (customers dock worldwide).
Low-latency writes where possible, but correctness first (no double spends).
Strong security, auditability, and backups.
Predictable failover and observability.
Respect data residency / regulatory rules.

Database for SeaVault Bank includes tables:
clients
clients_personal_data
employees
employee_personal_data
accounts
transactions
cards
payments
loans
