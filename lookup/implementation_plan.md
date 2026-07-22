# Implementation Plan — MSPantanal Lookup Agent (v1)

## Goal
Build a conversational assistant that answers questions about the MSPantanal program — usage
manual, real system data/records, and configuration/parameters — using Drive as the single
source, without diagnosing errors (the support agent's job).

## Interaction format (v1)
- Direct chat with Claude (via Claude.ai or Claude Code/Cowork), no dedicated interface for now.
- The analyst describes the question or what needs to be looked up in natural language.

## Agent reasoning flow
1. Receives the analyst's question (text and, optionally, a screenshot).
2. Classifies the type of query: usage/manual, data/records, or configuration.
3. If a screenshot comes along: classify it (database query → `Database`, ERP screen →
   `Software`, configuration screen → `Settings`) and use it as evidence. Uploading to Drive is
   manual — see "Out of scope".
4. Looks up the answer in the corresponding Drive folder (`Memory`, `Database`, `Software`, or
   `Settings`).
5. If the information isn't found: explicitly says it wasn't found in the knowledge base and asks
   the analyst whether there's another source or more context, instead of guessing.
6. If found: answers citing the document/folder/screenshot it came from.
7. If the question actually turns out to be an error/defect report (not a usage question or
   lookup): says this is a case for the support agent's workflow, doesn't try to diagnose it.

## Scope of v1 (do)
- Agent prompt/persona (CLAUDE.md)
- Screenshot classification (Database/Software/Settings) and use as evidence — the upload itself
  is manual (see "Out of scope")
- Text-based test cases (`tests/example-cases.md`)
- Manual validation: run 3-5 real lookup cases and check whether the agent follows the flow
  correctly (classifies the right type, cites the source, doesn't make up an answer)

## Out of scope for v1 (not doing now)
- Dedicated interface (form, web dashboard)
- Automatic integration with a ticketing system
- Automatic reply to the end customer
- Backend, database, or its own API
- Automatic upload of binary files (PDFs and screenshots) to Drive — tested and not reliable via
  chat: an image file requires reassembling base64 as text, the read tool truncates the content
  partway through even for small screenshots, and reconstructing it manually risks corrupting the
  file without being able to verify it. Upload stays manual

## v1 success criteria
- In at least 4 of the 5 test cases, the agent:
  - correctly classifies the query type (manual, data, or configuration)
  - cites the source used in the answer
  - doesn't make up information when it isn't found in the knowledge base
  - redirects to the support agent when the question is actually an error to diagnose

## Next version (v2, only after validating v1)
- If v1 works well in real use, evaluate a simple interface to reduce the friction of the analyst
  typing everything in free text.
