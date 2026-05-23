# Conversation Graph & System Logic Mapping
*This diagram is updated every time logic changes – always matches current system behavior*

## 📊 Conversation Flow Diagram
```mermaid
graph TD
    A[User Opens Telegram Bot] --> B{Main Menu}
    B -->|Option 1: Use Service| C[Input Details]
    C --> D{Input Valid?}
    D -->|✅ Yes| E[Process Payment]
    D -->|❌ No| F[Show Error + Rollback → Back to Menu]
    E --> G[Generate QR Code]
    G --> H[Save Data to Database]
    H --> I[Send Confirmation + QR to User]
    I --> J[End / Return to Menu]

    %% --- LOGIC MAPPING --- %%
    A -->|🔗 Code: /bot/start.js| A
    C -->|🔗 Code: /flows/input.js| C
    D -->|🔗 Code: /validation/check.js| D
    E -->|🔗 Code: /payment/processor.js| E
    G -->|🔗 Code: /utils/qr-generator.js| G
    H -->|🔗 Code: /database/insert.js| H
    F -->|🔗 Code: /middleware/error-handler.js| F