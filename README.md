# User Story Writer

Skill cho AI agent hỗ trợ kỹ thuật **User Stories** trong BABOK v3 (§10.48): từ
một nhu cầu/feature, sinh user story ngắn gọn thể hiện giá trị cho một stakeholder
cụ thể theo format `As a <who>, I need to <what>, so that <why>`, kèm acceptance
criteria.

Tài liệu viết bằng tiếng Việt, giữ nguyên thuật ngữ BABOK tiếng Anh (user story,
statement of value, who/what/why, acceptance criteria, conversation…).

## Purpose

Theo BABOK §10.48.1, user story là một phát biểu ngắn gọn về functionality/quality
cần để mang lại **giá trị cho một stakeholder cụ thể**. Skill tự động hoá việc viết
story từ mô tả nhu cầu.

## Cách dùng

```text
Bạn: Viết user story cho tính năng đặt lại mật khẩu qua email
AI:  [xác định who/what/why → Statement of Value → acceptance criteria]
```

Các cụm từ kích hoạt: "viết user story", "viết US", "tách feature thành user
story", "story cho tính năng", "viết story + acceptance criteria".

## Cấu trúc

```text
user-story-writer/
├── SKILL.md     ← kỹ thuật (Purpose / Description / Elements /
│                  Usage Considerations) + quy trình viết
└── README.md
```

`SKILL.md` được nạp vào context của agent.

## Cài đặt

Skill agent-agnostic (Claude, Antigravity/Gemini, Codex CLI, Cursor…). Clone repo
về đường dẫn skill của tool, hoặc cho agent đọc `SKILL.md` như context document:

```bash
git clone https://github.com/huyhn-ba-po/user-story-writer.git
```

## Phạm vi (theo Usage Considerations của BABOK)

User story cố tình ngắn gọn — không tự chứa đủ chi tiết; cần bổ sung qua
conversation, acceptance criteria và mô hình (§10.48.4). Để đặc tả luồng tương tác
dùng Sequence Diagrams hoặc Process Modelling; để đặc tả tiêu chí chấp nhận chi
tiết dùng Acceptance and Evaluation Criteria (§10.1).
