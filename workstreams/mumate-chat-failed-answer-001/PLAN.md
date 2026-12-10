# MuMate chat — a failed answer never costs QI

**Workstream:** `mumate-chat-failed-answer-001`
**State:** active
**Execution lane:** chat-failed-answer
**Plan revision:** 0.2
**Execution phase:** 2
**Execution state:** executing
**Parallelism:** none

## Goal and owner agreement

On 2026-11-18 a member asked the AI chat a question, saw "ขออภัยค่ะ ตอนนี้การเชื่อมต่อ Gemini ใช้เวลานานหรือมีปัญหา กรุณาลองใหม่อีกครั้ง" instead of an answer, and was charged 30 QI. The owner refunded that member by hand and decided that an answer the system did not give must never cost QI, and that the member must not learn which AI provider sits behind the chat. He said: "โอเค เปิด workstream ได้เลย แล้วแก้เลย ทดสอบ บน staging แล้วรอ 19:19 ค่อยปล่อยครับ".

How it fails today, read from the released code. Bazi races the reply against 35 seconds and catches every failure (timeout, AI error, engine error, aborted request). It replaces the answer with the fixed text above and streams it as an ordinary successful answer: HTTP 200, normal content frames, `[DONE]`, and no log line. The FE chat route charges after the stream when any byte arrived, so it cannot tell a failure from an answer and charges either way.

## Project links

| Project ID | Role |
|---|---|
| `bazi-sft-dataset` | Mark a failed answer in the stream, log its cause, new member-facing text |
| `mootech-fe` | Charge only when the stream completed with a real answer |
| `mumate-infra` | Existing staging and production release workflow |
| `ciel-os` | Plan, decisions and closeout |

## Boundaries

The stream stays OpenAI-shaped so every existing client still renders the text; the failure mark is one additional frame of the kind the Glass Box trace already uses, which current clients ignore. No log line carries a question, an answer or another member field. Prices, free quota, credits and the 35-second bound do not change. Refunds already charged stay a manual, per-member action on request (owner, 2026-11-18). Cancelling the AI request after the bound is a separate cost question, out of scope.

Both sides ship in one release, because the new text says no QI was taken and that is only true once the FE also changed. Bazi must not be released before slice 7 of `mumate-fe-db-resilience-001` has read its stall lines, which live only in the running container (no earlier than 2026-11-18T12:19Z).

## Revision 0.2 (owner, 2026-11-18 evening)

After the release a member was charged and saw "การเชื่อมต่อมีปัญหา ลองใหม่อีกครั้งนะ", and the team asked for a refund and proposed new wording. The owner asked for research and a fix, released together with the teammates' newly merged work, after checking it does not collide. He said: "ผมคิดว่า เราควร research เพื่อแก้ปัญหา อีกครั้งแล้ว ค่อย push ขึ้นไป และ release พร้อมกับของเพื่อนผมเลยครับ ก่อนแก้ อย่าลืมเชคก่อนนะว่า เพื่อแก้ให้หหรือยัง เดี่ยวทับกัน".

Research after revision 0.1, read without member content. The server no longer sends the old text. The FE route keeps reading Bazi after the member's connection is gone and charges at the end. Caddy logged several 223-byte responses a few seconds before such charges. A member whose network dies after the bytes left the server cannot be detected on the server at all. The chat screen also stores error replies in local history and sends them back as conversation context, so an old error stays on screen.

## Slices

- [1. Mark failed answers and stop the charge](slices/1.md)
- [2. Release both sides after slice 7's collection](slices/2.md)
- [3. No charge after the member is gone; clean history; team wording](slices/3.md)
- [4. Release with the teammates' merged work](slices/4.md)
