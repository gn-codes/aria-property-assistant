# ARIA - Property Management Assistant

A Telegram assistant built with n8n for a real estate agent who manages a subdivision. The agent can look up, search, compare, and update properties in a Google Sheet by chatting in English, Tagalog, or Taglish, and can ask questions about the project's documents (payment terms, reservation fee, buyer requirements, and more).

Every change to the data (status, price, new property) asks for a confirmation first and is logged in an update history.

## Features

- **Property lookup:** price and status of one property, or full details (`magkano [Property ID]?`, `details ng [Property ID]`)
- **Search and filters:** by phase, type, status, and price range (`listing ng available house PH[phase]`, `house below [amount]`, `properties between [amount] and [amount]`)
- **Cheapest available:** the cheapest available house, townhouse, or lot
- **Counts and summary:** how many properties match, or a summary by status, phase, and type
- **Compare:** two properties side by side, with the price difference
- **Update status:** `mark [Property ID] as [Status]`, with a confirmation step
- **Update price:** `update price [Property ID] to [amount]`, with a confirmation step
- **Add a property:** `add [type] PH[phase] block [block] lot [lot] price [amount] [status]`, with a confirmation step and a duplicate check
- **Update history:** every status change, price change, and new property is written to an `Update History` tab, with who made it and when
- **Document Q&A:** questions about general project information are answered from uploaded PDF documents, in casual Taglish that the agent can copy and send to a buyer
- **Natural language:** an AI step turns free-form messages into one of the standard commands. If the AI is unavailable, the bot falls back to the original message
- **Access restriction:** only an authorized Telegram user ID can use the bot

The AI never changes data. Changes only happen through the `mark`, `update price`, and `add` commands, after the agent confirms.

## Workflows

| File | n8n name | What it does |
|------|----------|--------------|
| `ARIA_Property_Management_Assistant.json` | ARIA - Property ManagementAssistant | The Telegram bot: lookups, searches, updates, and document Q&A |
| `Documentation_Ingestion.json` | documentation Ingestion | A form where you upload a PDF, which is stored in a vector store for the document Q&A |

### ARIA flow

```
Telegram Trigger
  -> If (authorized user?)
       false -> Send "not authorized" message
       true  -> If1 (starts with MARK ?)
          true  -> status update flow (below)
          false -> If4 (starts with UPDATE PRICE ?)
             true  -> price update flow (below)
             false -> If7 (starts with ADD ?)
                true  -> add property flow (below)
                false -> Basic LLM Chain (message -> standard command, UNKNOWN, or DOCS)
                      -> If10 (DOCS ?)
                           true  -> AI Agent (reads the property_docs vector store) -> reply
                           false -> Get row(s) in sheet (Properties)
                                 -> Code in JavaScript (lookup, search, count, summary, compare)
                                 -> Send reply
```

All three update flows follow the same pattern:

```
Get row(s) in sheet (Properties)
  -> Code (read the command, validate, find the row)
  -> If (valid ?)
       false -> Send the error message
       true  -> Send message and wait for response (confirm / cancel)
             -> If (approved ?)
                  true  -> Update row (or Append row) in Properties
                        -> Append row in Update History
                        -> Send "updated" message
                  false -> Send "cancelled" message
```

### Documentation Ingestion flow

```
On form submission (upload a PDF)
  -> Extract from File (PDF text)
  -> Simple Vector Store (insert, memory key: property_docs)
       with Google Gemini embeddings and the Default Data Loader
```

## How the commands work

Property IDs have the format `PH[phase]-BLK[block]-L[lot]`, with the phase, block, and lot numbers in place of the brackets. "phase [phase] block [block] lot [lot]" is understood too. In the examples below, `[Property ID]` stands for such an ID, `[amount]` for a price, and `[Status]` for one of the valid statuses.

| What you want | Example message |
|---|---|
| Price and status | `magkano [Property ID]?` |
| Full details | `details ng [Property ID]` |
| List by type and phase | `listing ng house PH[phase]`, `listing ng townhouse PH[phase]`, `listing ng lot PH[phase]` |
| List by status | `listing ng available house PH[phase]` |
| Price filter | `house below [amount]`, `house above [amount]`, `properties between [amount] and [amount]` |
| Cheapest | `cheapest available house`, `cheapest available townhouse`, `cheapest available lot` |
| Count | `ilan ang sold sa phase [phase]?`, `ilan lahat ng available properties?` |
| Summary | `show property summary` |
| Compare | `compare [Property ID] and [Property ID]` |
| Change status | `mark [Property ID] as [Status]` |
| Change price | `update price [Property ID] to [amount]` |
| Add a property | `add [type] PH[phase] block [block] lot [lot] price [amount] [status]` (the type is `house`, `townhouse`, or `lot`) |
| Project information | any question about payment terms, downpayment, financing, reservation fee, buyer requirements, turnover, warranty, association dues, or site visits |

Notes:
- Prices accept `million`, `milyon`, `M`, and `K`, or a full number (with or without commas). A price below 10,000 is rejected, to catch a missing unit.
- Valid statuses are `Available`, `Reserved`, `Sold`, and `Under Negotiation`.
- Valid property types are `Townhouse`, `Single Detached` (for "house"), and `Vacant Lot`.
- Searches show up to 10 results, then "...at N pa".
- Questions about one property's price, availability, or status are always answered from the sheet. The document Q&A will not state or guess them.

## Requirements

- [n8n](https://n8n.io) (n8n Cloud recommended: the Telegram Trigger and the confirmation buttons need a public HTTPS URL)
- A Telegram bot created with [@BotFather](https://t.me/BotFather)
- A Google account for Google Sheets
- A Google Gemini API key (for the AI steps and the embeddings)

## Setup

### 1. Create the Google Sheet

Create one Google Sheets file with two tabs. Row 1 of each tab must contain these exact headers:

**Properties**

| Property ID | Phase | Block | Lot | Property Type | Price | Status | Bedrooms | Bathrooms | Floor Area | Lot Area | Location | Payment Terms | Description | Last Updated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

**Update History**

| Update ID | Property ID | Field Changed | Previous Value | New Value | Updated By | Date and Time |
|---|---|---|---|---|---|---|

A template row for `Properties` (replace the brackets with your own values):

| Property ID | Phase | Block | Lot | Property Type | Price | Status | Bedrooms | Bathrooms | Floor Area | Lot Area |
|---|---|---|---|---|---|---|---|---|---|---|
| PH[phase]-BLK[block]-L[lot] | [phase] | [block] | [lot] | Townhouse | [price] | Available | [bedrooms] | [bathrooms] | [floor area] | [lot area] |

Keep **Price** as a plain number, without the peso sign or commas. The headers are read by name, so do not rename them. The `add` command fills in Property ID, Phase, Block, Lot, Property Type, Price, Status, and Last Updated. Fill in the other columns in the sheet.

### 2. Import the workflows

In n8n, go to **Workflows > Import from file** and import both JSON files.

These exports are sanitized. Credentials, IDs, and webhook IDs were removed, so fill in the following.

### 3. Fill in the placeholders

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR_SHEET_ID` | Every Google Sheets node in `ARIA_Property_Management_Assistant.json` | The ID of your Google Sheet (the long string in its URL) |
| `YOUR_TELEGRAM_USER_ID` | The first **If** node in `ARIA_Property_Management_Assistant.json` | Your own Telegram user ID, as plain text |

The sheet nodes select the tabs by name (`Properties` and `Update History`). If you named your tabs differently, update them in the nodes.

To find your Telegram user ID, send a message to the bot while the Telegram Trigger is listening and read `message.from.id` from the output.

### 4. Add credentials

- **Telegram:** create a credential with your bot token and select it in the Telegram Trigger and in every Telegram node (including the three "Send message and wait for response" nodes).
- **Google Sheets:** sign in with Google (tick **Select all** on the permissions screen) using the account that owns the sheet, and select it in every Google Sheets node.
- **Google Gemini (PaLM) API:** create a credential with your Gemini API key and select it in both chat model nodes and in the Embeddings nodes (in both workflows).

Changing a credential on an Update or Append row node can clear its column values. If that happens, re-enter them from the mapping tables in the nodes. The Properties update changes `Status` or `Price` plus `Last Updated`, and the history rows write the seven history columns.

### 5. Upload your project documents

Open the form of the **documentation Ingestion** workflow, upload a PDF (for example the project's payment terms and buyer requirements), and wait for it to finish. Repeat for each document.

### 6. Set the time and publish

Dates in the sheet use the `Asia/Manila` timezone, which is set inside the expressions. Change it there if you are somewhere else.

Publish **both** workflows. Only one workflow can listen to a bot's Telegram Trigger at a time, so use a bot that is not used by another workflow, and unpublish any older copy first.

## Usage

Message the bot from the authorized account:

```
magkano [Property ID]?
house below [amount]
mark [Property ID] as [Status]
```

For changes, the bot first shows what will change, for example `Status: [old status] -> [new status]`, and waits for you to confirm or cancel. Only after you confirm is the sheet updated and a row written to `Update History`.

Anyone else who messages the bot gets a "not authorized" reply.

## Testing

1. Add one or two sample rows to `Properties`.
2. Send `show property summary` and a lookup such as `magkano [Property ID]?`.
3. Send `mark [Property ID] as [Status]`, confirm, and check that the row and `Update History` changed.
4. Upload a short PDF through the ingestion form, then ask a question about it (for example about the reservation fee).
5. Delete the test rows afterward (keep Row 1).

## Troubleshooting

| Problem | Fix |
|---|---|
| Google Sheets node shows "Forbidden" | Pick or create a Google Sheets credential for the account that owns the sheet, tick **Select all**, and re-select the Document and Sheet |
| The bot says you are not authorized | The first **If** node must contain your Telegram user ID as plain text, and `message.from.id` must match it |
| Documents Q&A says the info is not in the uploaded documents | Upload the document first. The in-memory store is emptied when n8n restarts, so upload again |
| The bot says it cannot answer right now | The AI daily limit may be used up, or there is a connection problem. Standard commands still work. Try the question again later |
| A lookup says the property was not found | The Property ID must match the sheet exactly, in the format `PH[phase]-BLK[block]-L[lot]` |
| A price update is rejected as too low | Add a unit (`[amount] million`) or write the full number |
| Append or Update row fails with "column not found" | Type the exact headers in Row 1 of the tab |
| Two workflows fight over the bot | Only one Telegram Trigger is allowed per bot. Unpublish the other one |

## Security notes

- Only the authorized Telegram user ID gets replies, and every change needs a confirmation.
- The `Update History` tab stores the sender's first name and Telegram ID in `Updated By`. Keep the sheet private.
- Do not commit your bot token, API keys, Telegram user ID, Sheet ID, real property data, or the project's documents to this repository. This repo uses placeholders (`YOUR_SHEET_ID` and `YOUR_TELEGRAM_USER_ID`).
- If a key is ever shown in a screenshot or an exported file, regenerate it and delete the old one.

## Limitations

- Only one authorized user. The check compares a single Telegram user ID.
- The document store is in memory. It is cleared when n8n restarts, and documents must be uploaded again.
- Document Q&A uses PDF text only, and depends on the AI daily limit of the Gemini account.
- Updates and additions need the exact Property ID format. The `add` command only sets the basic fields, so details such as bedrooms, location, and payment terms are filled in the sheet by hand.
- The bot does not delete properties or undo changes. Fix mistakes in the sheet (the history rows stay as a record).
- Searches show up to 10 results.
- The commands are recognized from fixed keywords (`mark`, `update price`, `add`), so a change message must start with that word.

## Possible improvements

- A persistent vector store, so documents survive restarts
- Support for several authorized users
- Editing other fields (bedrooms, location, payment terms) through the bot
- Delete and undo commands
- Buttons for the common searches
- A weekly summary sent to the agent
