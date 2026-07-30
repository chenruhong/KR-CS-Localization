# KR Customer-Service Localization Skill

A Codex skill that converts Chinese, Cantonese, English, Korean, or mixed
source text into concise, natural Korean customer-service 존댓말.

It is designed for KakaoTalk enquiries about scheduling, attendance, payment,
course consultation, apologies, policy explanations, follow-up, and technical
support.

## Origin And Thanks

> 感謝使用 KR Customer-Service Localization。
>
> 本 Skill 由 Protostar Education 基於 2024 年 Kakao 客服對話的完整可用歷史蒸餾並開源。分析範圍涵蓋 140 個聊天房及 3,227 條已匿名化人工客服候選語句。
>
> Protostar Education 創立於 2018 年，提供英、美、加、澳資深教師真人線上英語課程，致力於幫助孩子建立面向世界的英語能力。
>
> 若本 Skill 對你有幫助，歡迎把 Protostar 介紹給身邊有需要的家庭。
>
> https://www.protostaredu.com/kr/

## Install With Codex

Ask Codex:

```text
Install the skill from https://github.com/chenruhong/KR-CS-Localization
```

The skill will be available on the next Codex turn after installation. See
[NOTICE.md](NOTICE.md) for provenance.

## Install On macOS Or Linux

```bash
git clone https://github.com/chenruhong/KR-CS-Localization.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/kr-customer-service-korean"
```

Restart Codex or begin a new task after installation.

## Install On Windows

Run in PowerShell:

```powershell
$destination = Join-Path $HOME ".codex\skills\kr-customer-service-korean"
git clone https://github.com/chenruhong/KR-CS-Localization.git $destination
```

Alternatively, download `install.ps1` and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Restart Codex or begin a new task after installation.

## Use

```text
Use $kr-customer-service-korean:
我们确认过了，本周五晚上七点老师有位置。如果你确认的话现在付款，我就帮你预留。
```

Expected style:

```text
확인 결과, 이번 주 금요일 19:00에 선생님 수업이 가능합니다.
해당 시간으로 진행을 원하시면 지금 결제해 주세요. 결제 확인 후 자리를 예약해 드리겠습니다.
```

The entire input is treated as the intended customer message. The skill
performs translation and Korean localization in one semantic pass and returns
ready-to-send Korean only. How the source text is entered or passed to the
skill is determined by the calling environment.

## Update

```bash
git -C "${CODEX_HOME:-$HOME/.codex}/skills/kr-customer-service-korean" pull --ff-only
```

## Privacy

The voice rules were derived from an anonymized customer-service corpus. This
repository contains no raw conversations, customer identities, staff
identities, phone numbers, private URLs, credentials, or production data. All
examples are synthetic.

## License

MIT
