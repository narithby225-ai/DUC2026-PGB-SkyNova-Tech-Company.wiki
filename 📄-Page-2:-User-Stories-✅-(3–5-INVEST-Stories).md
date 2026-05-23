# User Stories (INVEST Criteria)
*INVEST = Independent, Negotiable, Valuable, Estimable, Small, Testable*

## 1. As a user, I want to interact with the Telegram Bot easily, so I can access services quickly
- ✅ Independent: Works standalone
- ✅ Negotiable: Can adjust commands/menus
- ✅ Valuable: Core purpose of the bot
- ✅ Estimable: Clear scope to build
- ✅ Small: Focused only on basic interaction
- ✅ Testable: Send command → get correct response

## 2. As a user, I want to pay via the system and receive a QR code, so I can complete transactions securely
- ✅ Independent: Does not depend on other features
- ✅ Negotiable: Support multiple payment methods
- ✅ Valuable: Key business feature
- ✅ Estimable: Known effort for payment + QR
- ✅ Small: Only payment → QR generation
- ✅ Testable: Make payment → verify QR generated

## 3. As an admin, I want all data inserted correctly into the database, so records are accurate and traceable
- ✅ Independent: Separate from user interface
- ✅ Negotiable: Define required fields
- ✅ Valuable: Ensures data integrity
- ✅ Estimable: Clear database structure
- ✅ Small: Focused only on data saving
- ✅ Testable: Perform action → check database values

## 4. As the system, I want to handle errors gracefully, so bad input never breaks or locks the workflow
- ✅ Independent: Error handling logic
- ✅ Negotiable: Define error messages
- ✅ Valuable: Prevents system failure
- ✅ Estimable: Standard error handling
- ✅ Small: Only rollback/recovery
- ✅ Testable: Enter invalid data → confirm no crash, proper rollback