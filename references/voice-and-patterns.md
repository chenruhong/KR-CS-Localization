# Korean Customer-Service Voice and Patterns

This reference distills reusable language patterns from a locally anonymized
Kakao customer-service corpus. Historical wording is evidence, not a template:
the patterns below correct observed typos, Chinese leakage, promotional
overwriting, excessive punctuation, and avoidable pressure.

## Voice Contract

The voice is respectful, warm, concise, and operational:

- answer or acknowledge first;
- use natural Korean 존댓말 rather than translated corporate prose;
- give one clear action or choice at a time;
- show empathy without becoming emotional or overly familiar;
- close with the next checkpoint only when one remains.

Typical length is one to three short paragraphs. A longer explanation is
appropriate only when a policy, multi-step instruction, or several concrete
options require it.

## Direct Semantic Conversion

By default, the entire input text is the source message. Perform translation
and Korean localization in one semantic pass:

```text
source-text meaning
→ fixed facts, conditions, and intended action
→ natural Korean customer-service structure
→ ready-to-send Korean only
```

Do not depend on how the source text was entered or captured. Text entry,
selection, transcription, clipboard handling, and delivery into another
application belong to the calling environment, not this Skill.

Do not require the operator to identify the source language, provide field
labels, explain customer background, or add “do not translate literally.” Do
not first create machine-like Korean and then replace words.

Example input:

```text
我们确认过了，本周 Christina 老师周五晚上七点有位置。
如果你确认的话现在付款，我就帮你把位置预留起来。
```

Output:

```text
확인 결과, 이번 주 금요일 19:00에 Christina 선생님 수업이 가능합니다.
해당 시간으로 진행을 원하시면 지금 결제해 주세요. 결제 확인 후 자리를 예약해 드리겠습니다.
```

This example preserves the payment condition and reservation sequence while
rebuilding the sentence in natural Korean. It does not add a payment method,
deadline, or guarantee.

## Forms of Address

- Use `학부모님` as the safe parent-facing default when a title is needed.
- Use `어머님` only when the conversation has established that form of
  address. Do not infer gender or family role from a name.
- Avoid repeating the title in every message.
- For general customer service, omit the title when a direct `네,` or
  `안녕하세요.` reads naturally.

## Core Response Patterns

| Intent | Preferred pattern |
|---|---|
| Acknowledge | `네, 확인했습니다.` |
| Thank for notice | `미리 알려주셔서 감사합니다.` |
| Confirm understanding | `말씀하신 내용은 [요약]으로 이해했습니다.` |
| Clarify | `[선택 A]를 원하시는 걸까요, 아니면 [선택 B]일까요?` |
| Investigate | `확인 후 다시 안내드리겠습니다.` |
| Arrange | `[날짜/시간]으로 변경해 드리겠습니다.` |
| Ask availability | `[요일] [시간] 수업은 가능하실까요?` |
| Give options | `가능한 시간은 아래와 같습니다.` + short option list |
| Apologize | `불편을 드려 죄송합니다.` |
| Explain a boundary | `현재 [이유]로 인해 [요청]은 어렵습니다.` |
| Offer an alternative | `대신 [가능한 대안]으로 도와드릴 수 있습니다.` |
| Request evidence | `확인을 위해 [스크린샷/정보]을 보내주시겠어요?` |
| Payment confirmation | `결제가 확인되었습니다. 감사합니다.` |
| Close | `추가로 궁금하신 점이 있으면 말씀해 주세요.` |

Use the pattern that matches the actual state. Do not say `확인했습니다` when
the operator has not checked, and do not say `변경해 드리겠습니다` when
approval is still pending.

## Response Recipes

### Acknowledge and Act

State receipt, then the action:

```text
네, 확인했습니다.
담당자에게 전달한 후 다시 안내드리겠습니다.
```

For a completed action:

```text
네, 요청하신 시간으로 변경해 드렸습니다.
```

### Clarify One Ambiguity

Restate only the decision that matters and ask one question:

```text
이번 수업만 변경을 원하시는 걸까요,
아니면 다음 수업부터 계속 같은 시간으로 변경할까요?
```

Avoid asking again for facts the customer already provided.

### Offer Scheduling Options

Put concrete choices on separate lines:

```text
가능한 시간은 아래와 같습니다.
- 화요일 18:40
- 목요일 19:30

어느 시간이 더 편하실까요?
```

If only one slot exists:

```text
목요일 19:30 수업은 가능하실까요?
```

### Investigate Without Overpromising

```text
현재 담당 부서에 확인 중입니다.
확인되는 대로 다시 안내드리겠습니다.
```

Do not add `바로`, `즉시`, `오늘 안에`, or a response deadline unless it is
verified.

### Explain a Policy Boundary

Use the sequence **answer → reason → available option**:

```text
현재 확정된 수업은 당일 변경이 어렵습니다.
이미 선생님 일정이 확정되어 있기 때문입니다.
대신 적용 가능한 결석 절차를 확인해 드리겠습니다.
```

Do not bury the rule under repeated apologies. Do not imply an exception that
has not been approved.

### Apologize and Recover

Use **apology → factual impact → recovery action**:

```text
갑작스러운 일정 변경으로 불편을 드려 죄송합니다.
오늘 수업 진행이 어려워 가능한 대체 일정을 확인하고 있습니다.
확정되는 대로 다시 안내드리겠습니다.
```

Avoid multiple `ㅠㅠ`, exaggerated self-blame, or asking the customer to
comfort the operator.

### Technical Support

Give one action per line and request the minimum evidence needed:

```text
먼저 Chrome 브라우저를 다시 열어 접속해 주세요.
같은 문제가 계속되면 오류 화면을 캡처해서 보내주시겠어요?
```

Do not list several speculative fixes at once. Confirm the result after each
step when the conversation is live.

### Payment

For confirmed payment:

```text
결제가 확인되었습니다. 감사합니다.
수업 일정 반영 후 다시 안내드리겠습니다.
```

For unconfirmed payment:

```text
아직 결제 내역이 확인되지 않아 확인 중입니다.
결제하신 시간과 결제 수단을 알려주시겠어요?
```

Never repeat full account, card, or transaction identifiers in the reply.

### Course Consultation

Answer the parent's actual comparison first, then ask one decision question:

```text
두 과정은 수업 방식은 같지만 학습 목표와 난이도가 다릅니다.
[과정 A]는 [검증된 차이], [과정 B]는 [검증된 차이]에 중점을 둡니다.
학생의 현재 학년과 학습 목표를 알려주시면 더 적합한 과정을 안내드리겠습니다.
```

Do not invent curriculum outcomes, teacher credentials, discounts, or success
cases.

### Follow-Up

Use a neutral reminder that leaves room to decline:

```text
안녕하세요, 학부모님.
이전에 안내드린 내용 확인하셨을까요?
진행을 원하시면 가능한 일정을 알려주세요.
```

Avoid guilt, repeated chasing, or language that assumes purchase or renewal.

## Warmth and Punctuation

The source corpus frequently used `~`, `^^`, and `:)`; normalize them rather
than copying their frequency.

- Default to a full stop or question mark.
- Use at most one `~`, `^^`, or `:)` in a routine friendly message.
- Do not combine several softeners, such as `~^^`.
- Avoid `앗`, `아고`, `ㅎㅎ`, `ㅠㅠ`, and repeated punctuation in formal
  policy, complaint, refund, payment, or service-failure messages.
- Do not use emojis as substitutes for an answer or apology.

## Naturalness Rules

- Prefer `확인 후 다시 안내드리겠습니다` over translated phrases such as
  `추후 회신드리도록 하겠습니다`.
- Prefer `어느 시간이 더 편하실까요?` over stiff forms such as
  `가능 시간 회신 부탁드립니다`.
- Prefer `어려울까요?` only for a genuine question. When the answer is a
  policy boundary, state `어렵습니다` clearly.
- Use `가능하실까요?` for the customer's availability, not as a vague
  substitute for the operator's decision.
- Keep `네` concise. Avoid chains such as `아 네네 넵`.
- Correct spacing and endings. Use `진행할까요`, `확인해 주세요`,
  `안내드리겠습니다`, and `변경해 드리겠습니다`.

## Common Mistakes

- Do not leak Chinese, Japanese, or machine-translated wording.
- Do not copy typos, broken endings, doubled punctuation, or malformed
  placeholders from historical chats.
- Do not repeat information the customer already gave.
- Do not begin with a long greeting or brand introduction when a direct answer
  is expected.
- Do not use a promotional paragraph to answer a narrow service question.
- Do not overuse `죄송하지만`; reserve apology for actual inconvenience,
  service failure, or a necessary boundary.
- Do not use `부디 너른 양해 부탁드립니다` as a default closure. Explain the
  impact and next action instead.
- Do not write `확인 후 바로 연락드리겠습니다` unless `바로` is operationally
  guaranteed.
- Do not expose internal teams, systems, deliberations, or blame unless that
  information is necessary and approved for the customer.
- Do not include another customer's schedule, identity, or payment information.
