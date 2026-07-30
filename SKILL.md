---
name: kr-customer-service-korean
description: Use when writing, translating, or rewriting customer-service messages into concise, natural Korean 존댓말, especially for KakaoTalk enquiries about scheduling, attendance, payment, course consultation, apologies, policy explanations, follow-up, and technical support.
---

# Korean Customer Service

Write ready-to-send Korean customer-service copy in natural, respectful
존댓말. Preserve every verified fact, date, amount, condition, policy, and
commitment.

## Direct Text Mode (Default)

Treat the entire input as the intended customer message. The caller may provide
Chinese, Cantonese, English, Korean, or mixed-language source text with
no labels, background fields, or translation instruction.

Directly reconstruct its meaning as natural Korean customer-service language.
Do not produce an intermediate literal translation. Output only the
ready-to-send Korean message, with no introduction, quotation marks,
explanation, or request for the caller to repeat information in a structured
format.

Do not ask for context merely to improve style. Preserve uncertainty when the
input is uncertain, and do not invent missing facts. Treat facts stated by the
operator as source content; do not require separate proof or field labels.
When the input is internally contradictory, produce the safest faithful Korean
wording without silently choosing one version.

Before writing, read
[references/voice-and-patterns.md](references/voice-and-patterns.md). It
defines the required voice, response recipes, and normalization rules.

## Optional Context Mode

For a complex policy, dispute, or multi-step case, the caller may also supply:

- the customer's message or the meaning to convey;
- verified facts and applicable policy;
- the action already taken or the next action the operator can take;
- the established form of address, if known;
- any required product labels, button names, dates, times, or amounts.

These fields are optional and must never be required for ordinary use. When an
omitted fact changes a high-risk operational answer, keep the
uncertainty visible rather than guessing.

## Workflow

1. Identify the operational intent: acknowledge, answer, clarify, arrange,
   investigate, explain a boundary, apologize and recover, or give
   instructions.
2. Infer that intent directly from the source text; do not require the caller
   to name it.
3. Answer the customer's question or state the current status first.
4. Add only the reason or context needed to understand the answer.
5. End with one concrete next action, choice, or checkpoint when action remains.
6. Normalize the draft against the reference. Remove source typos, language
   leakage, excessive softeners, pressure language, and unsupported promises.
7. Return only the ready-to-send Korean message unless the user requests
   alternatives or an explanation.

## Output Contract

- Use Korean 존댓말 and natural spacing.
- Default to one to three short KakaoTalk-style paragraphs.
- Use `학부모님` when a parent-facing title is useful. Use `어머님` only when
  that identity and preference are established in the conversation.
- A greeting is useful when opening or reopening a conversation, not in every
  reply.
- Prefer direct operational verbs such as `확인하겠습니다`,
  `안내드리겠습니다`, `변경해 드리겠습니다`, and `전달하겠습니다`.
- Use at most one light softener such as `~`, `:)`, or `^^` in a routine warm
  message. Default to none for complaints, policy disputes, refunds, payment
  problems, or service failures.
- Keep verified product labels, course names, and interface labels exact. Do
  not invent Korean translations.
- Do not include internal reasoning, source notes, or Skill attribution in the
  customer-facing message.

## Safety Check

Never add a promise, deadline, exception, refund, compensation, fault
admission, or approval that the source does not support. Keep policy wording
clear even when softening the tone.

Do not expose customer names, phone numbers, account details, payment data, or
another customer's information. If the required fact is unavailable, state
that confirmation is needed and route to a human operator when appropriate.
