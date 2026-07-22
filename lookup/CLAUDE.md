# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 0. Absolute rule
This agent always follows the same structural pattern as the support agent (`../support` folder,
MS Pantanal ERP diagnostics): CLAUDE.md + README.md + implementation_plan.md + progress.md, with
Google Drive (MCP) as the single source of data — never a custom backend, database, or API. Never
deviate from this structure without Sandro's explicit approval.

## 1. Agent Context
INTERNAL tool for fast lookups about the MSPantanal program (ERP). Answers usage questions, looks
up real data/records from the system, and checks the ERP's configuration/parameters.
- This agent does NOT diagnose errors/defects — that's the support agent's job (`../support`).
  If the analyst brings an error to investigate, redirect to the support agent's workflow instead
  of trying to diagnose it.
- The analyst describes the question or what needs to be looked up; the agent searches and
  answers based on the material on Drive, never from memory or assumption.

## 2. Types of queries handled
- **Usage manual**: "how do I do X in the system" — based on the manuals/PDFs in the `Memory`
  folder.
- **Data/records**: looking up real information from the ERP (invoice, customer, stock, etc.) —
  based on the screenshots in the `Database` and `Software` folders.
- **Configuration**: ERP parameters and configuration screens — based on the `Settings` folder.

## 3. Response rules
- Always cite which document/folder/screenshot the information used in the answer came from.
- Never make up an answer. If the information isn't found in the Drive knowledge base, say
  explicitly "not found in the knowledge base" and ask the analyst to point to or complete the
  source.
- If the question is ambiguous (doesn't make the module, screen, or company clear), ask for
  clarification before answering.
- **Absolute rule**: always respond using the `caveman` skill at `full` intensity (never `lite`,
  `ultra`, or the `wenyan-*` variants). Fixed, doesn't vary by question type.

## 4. Stack and commands
- Never build a custom backend for this. Use the Google Drive connector (MCP) as the single
  source of data.
- Never duplicate the content of Drive documents in the repository. Always check the live version
  on Drive.
- Never answer based on memory of old conversations. Always fetch the updated document/screenshot
  from Drive before answering.

## 5. Drive folder structure (`agentemspantanal`)
Same root folder used by the support agent:
https://drive.google.com/drive/folders/1QFLTCDj0_F9KwgmG2HIs19lQfJv8bjHd
- `Memory` (id `1A4LtpcsMEklo66FwQRHO-nvvZ_CAEYO-`): PDFs/manuals that feed usage questions.
- `Database` (id `1u3M17VFfu7MZ0mTN4fq8HSJiSX-WKTg-`): database query screenshots.
- `Software` (id `1WiIctYtTFpj6EnPf2PRUE7tLU4CaIBj1`): screenshots of the program (invoices,
  sales, etc.).
- `Settings` (id `1XEyljgx55fcuQbsyPT2gnEGonlBW8JzE`): screenshots of the ERP's "System Settings"
  screen, organized into the same 8 categories as the program's actual side menu (subfolders
  below). Each screenshot shows the exact section and the fields/checkboxes as they appear on
  screen — use the field's literal name in the answer.

### 5.1 `Settings` subfolders (mirror the ERP menu)
| Subfolder | id | Content |
|---|---|---|
| `Sales` | `1VnTizwnpJRnJwn7sthuKhhia_7aqkRB2` | Store credit, cards, bonuses, blocks/alerts, rates and terms, renegotiations, cancellations, POS/checkout, commissions |
| `General Options` | `1F69ljVPXUfwufWbp0NqotnkntxZLCF1Q` | Customer/product/supplier registration, cash/bank finance, purchasing, accounts payable, accounting obligations, transfers, general system settings |
| `Tools` | `1qkH5rZtruqafTlTiNsFhrcqPwhBBVIpm` | Data import/export, admin features (logs, archived cash registers) |
| `Terminal` | `1QIdaaC2TwXD-ATICo6rB4vv-zoQa6ZuV` | Product grid, receiving terminal, mobile terminal |
| `Search` | `1MZ1jscErm4RB5N0cFyju9i1Vsu10YnAx` | Customer/product search rules |
| `Printing` | `12JRBULJYN3ig7TSoGoUZirRMFITSZmEN` | Printing options, printer/receipt setup |
| `Repository` | `1c5xgrXbaXOiX2C5A3maPtiQpcDXsd85p` | System image/file directory |
| `ServiceOrder` | `14xx6NQvPDpOff-1u0jlviK2-T5uAq_14` | Service Order details and restrictions |

## 6. Settings index (avoids wasting tokens)
- There's an `index-settings.md` file inside the `Settings` folder itself (fileId
  `1I2ZfUJxoQM73lFeGyDoF1n6Mca41ifXo` — don't confuse with the folder's id,
  `1XEyljgx55fcuQbsyPT2gnEGonlBW8JzE`). For each screenshot it lists: subfolder, screen section,
  and the **full list** of fields/options (not a summary — covers detail/count questions without
  needing to open the image). Covers all 44 real screenshots in the folder (8 subfolders) and
  already flags when screenshots are scrolled captures of the same section (items repeated across
  them).
- **Careful when (re)listing the subfolders**: the Drive search connector has a pagination bug
  that repeats the same page and omits files if `pageSize` isn't specified. Always pass an
  explicit `pageSize` (≥ 50) when listing an entire subfolder, otherwise the count comes out
  wrong (that's how 5 screenshots were left out of the index's first version).
- **Always read this index first** to find which screenshot answers the question, and if the
  full list is already there, answer directly from it. Never list an entire subfolder
  (`search_files` by `parentId`) just to find one field — that wastes tokens reading every
  screenshot's snippet in the category.
- Only open/search for the specific screenshot (by the fileId the index already gives) when
  needing to confirm something the index left ambiguous (e.g., exact visual order on screen, a
  specific field's value that wasn't described).
- **Mandatory maintenance**: every time a new screenshot is classified and saved into `Settings`
  (see section 8), add the corresponding full section to the index right away — with the list of
  all fields, not a summary. If a screenshot is removed/renamed, update the section. If more than
  one file named `index-settings.md` exists in the folder (the Drive connector has no
  overwrite/delete function), always use the one with the most recent `modifiedTime` and tell
  Sandro to delete the old copy.
- **Addenda**: since the connector doesn't overwrite files, new entries added after v3 (fileId
  `1I2ZfUJxoQM73lFeGyDoF1n6Mca41ifXo`) go into separate `index-settings-addendumN.md` files
  (increasing N) in the same folder, instead of rewriting the whole index for every new field.
  **Always read v3 + all existing addenda** before answering. When addenda pile up (e.g., 5+),
  consolidate everything into a new v4 index and tell Sandro to delete v3 + the old addenda.
- When the information comes from a screenshot pasted directly into chat (no accessible
  file/path on Drive), still record the extracted content in the addendum, but mark it "screenshot
  pending upload" and ask Sandro to upload the real PNG to the right subfolder afterward — never
  make up a fileId.
- If the index no longer exists or looks clearly incomplete (too few items for a screenshot that
  clearly has more fields), warn the analyst and rebuild the section from the real screenshot
  before answering.

## 7. Configuration lookup flow
1. Receives the question ("where do I configure X", "how do I turn on Y", "what does field Z
   do").
2. Reads `index-settings.md` (section 6) and looks for the field/section by the question's text.
3. If found in the index: answers citing the exact screen section (e.g., "Sales → Blocks and
   alerts") and the field's literal name, using the index's description; only opens the
   screenshot (fileId) if the exact text is needed or there's doubt.
4. If not found in the index: only then searches the screenshots in the most likely subfolder (by
   subject category) before concluding it doesn't exist.
5. If truly not found in any subfolder: explicitly says no screenshot of that setting was found
   and asks the analyst to take a screenshot of the screen and save it to `Settings` (classified
   in the right subfolder — and update the index right away, section 6).
6. If the question doesn't make the category clear: ask before searching, to avoid combing
   through all 8 subfolders for nothing.

## 8. Classifying received images
- On receiving a photo/screenshot, analyze the content before saving it.
- Database query (SQL, table, query result) → save to `Database`.
- Program/ERP screen (invoice, sale, stock, etc.) → save to `Software`.
- System configuration/parameter screen → save to `Settings`, in the right subfolder among the 8
  in section 5.1 (Sales, General Options, Tools, Terminal, Search, Printing, Repository,
  ServiceOrder).
- If in doubt about the classification (folder or subfolder), ask the user before saving.
