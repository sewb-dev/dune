# Data Ingestion Strategy: The "Inbox" Workflow

## 1. Inputs & Sources
- **Manual Entry**: Single transaction logging via UI.
- **Bank Statement Import**: 
    - Format: CSV
    - **Requirement**: User MUST specify the **Date Format** (e.g., DD/MM/YYYY) during upload to prevent normalization errors.

## 2. Background Processing Pipeline
Once data is ingested, it enters a background queue for AI processing.

### A. Normalization
- The application parses the raw CSV/Input.
- Each log entry is converted into a **Standard Schema**:
    - `Date` (ISO 8601)
    - `Amount`
    - `Merchant/Source` (Normalized name, e.g., "UBER *TRIP" -> "Uber")
    - `Description` (Original text)

### B. Intelligent De-duplication
- **Check**: The system compares new entries against historical logs.
- **LLM Logic**: The LLM analyzes fuzzy matches (e.g., date offsets, slightly different merchant names).
- **Verdict**:
    - If a match is found, the new record is marked as `Potential Duplicate`.
    - Information about the matching *existing* record is attached to the new staged items for user context.

### C. Smart Categorization
- The LLM assigns a category to each transaction (e.g., `Self-Transfer`, `Entertainment`, `Gym`, `School Fees`).
- **Scoring**: A confidence score (0-100%) is assigned to each categorization.
- **Transfers**: "Self-Transfer" is a valid category. We rely on the user importing statements for both sides of the transfer; the net worth calculation will naturally balance out (Asset A - $X, Asset B + $X).

## 3. Staging & User Review (The Inbox)
The processed output is presented in a "Staging" UI.

### User Actions
- **View Decisions**: User sees the parsed data, the assigned category, and the AI's confidence score.
- **Handle Duplicates**: User reviews items marked `Potential Duplicate` and chooses to **Merge** or **Keep Separate**.
- **Edit**: User can correct any field (Amount, Date, Category). 
    - *Feedback Loop*: The system records if a user overrides the AI's category to improve future accuracy.
- **Approve**: User confirms the batch.

## 4. Persistence
- Only **Approved** transactions are written to the permanent `Transactions` ledger.
- Rejected items are discarded or archived.