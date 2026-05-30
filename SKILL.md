---
name: user-story-writer
description: |
  Hiện thực kỹ thuật User Stories (BABOK v3 §10.48): từ một nhu cầu/feature, sinh
  user story ngắn gọn thể hiện giá trị cho một stakeholder cụ thể theo format
  "As a <who>, I need to <what>, so that <why>", kèm acceptance criteria. Dùng khi
  user nói "viết user story", "viết US", "tách feature thành user story", "story
  cho tính năng", "viết story + acceptance criteria", "chia backlog", kể cả nói
  tắt "viết story đi". KHÔNG dùng cho: đặc tả use case chi tiết, PRD/SRS, hay mô
  hình hoá luồng (dùng activity-diagram-builder / mermaid-sequence-diagram).
---

# User Story Writer

Skill này hiện thực kỹ thuật **User Stories** trong BABOK v3 (§10.48). Thuật ngữ
kỹ thuật giữ nguyên tiếng Anh theo BABOK.

## Purpose (Mục đích)

> *"A user story represents a small, concise statement of functionality or quality
> needed to deliver value to a specific stakeholder."* — BABOK v3, §10.48.1

Skill sinh các user story ngắn gọn từ mô tả nhu cầu/feature, tập trung vào **giá
trị cho một stakeholder cụ thể**.

## Description (Mô tả)

Theo BABOK §10.48.2, user story nắm bắt nhu cầu của một stakeholder cụ thể bằng
tài liệu ngắn, đơn giản; làm cơ sở để **prioritize, estimate, plan** giải pháp.
Một story điển hình là một-hai câu mô tả *ai* có nhu cầu, *mục tiêu* họ muốn đạt,
và thông tin cần để hiểu scope của story. User story còn dùng để: nắm bắt &
ưu tiên nhu cầu; làm cơ sở estimate/plan; **sinh user acceptance test**; làm đơn
vị trace requirement; làm đơn vị quản lý & báo cáo.

Lưu ý của BABOK: bản thân story **không nắm bắt mọi thứ** về nhu cầu — thông tin
được bổ sung qua *conversation* và modelling thêm khi story được triển khai.

## Elements (Các thành phần)

Theo §10.48.3:

| Element | Nội dung |
|---|---|
| **Title** (optional) | Mô tả một activity stakeholder muốn làm; cụm động từ chủ động (giống cách đặt tên use case) |
| **Statement of Value** | Không có cấu trúc bắt buộc. Format phổ biến gồm 3 phần: **Who** (user role/persona) · **What** (action/behaviour/feature/quality cần) · **Why** (lợi ích/giá trị nhận được). |
| **Conversation** | Story là điểm khởi đầu cho trao đổi với stakeholder để hiểu rõ feature và giá trị — không thay thế phần thảo luận đó |
| **Acceptance Criteria** | Tiêu chí xác định ranh giới của story, định nghĩa solution cần cung cấp gì để mang lại giá trị (xem Acceptance and Evaluation Criteria, §10.1) |

**Format Statement of Value** (BABOK nêu trực tiếp):
- `As a <who>, I need to <what>, so that <why>.`
- Hoặc `Given… When… Then…`

## Quy trình tạo

1. **Xác định stakeholder (Who)** — role/persona cụ thể, không ghi "user" chung chung.
2. **Xác định nhu cầu (What)** — một action/feature/quality; giữ story **nhỏ và
   tập trung** vào một giá trị.
3. **Xác định giá trị (Why)** — lợi ích stakeholder nhận được.
4. **Viết Statement of Value** theo format `As a <who>, I need to <what>, so that <why>`.
   Đặt Title (tuỳ chọn) bằng cụm động từ chủ động.
5. **Bổ sung Acceptance Criteria** — tiêu chí pass/fail hoặc Given/When/Then xác
   định ranh giới story (tham chiếu §10.1).
6. **Tách nếu quá lớn** — nếu một story gộp nhiều giá trị/role → tách thành nhiều
   story nhỏ hơn.

## Usage Considerations

Theo §10.48.4:

### Strengths
- **Dễ hiểu** với stakeholder.
- Có thể phát triển qua **nhiều kỹ thuật elicitation** khác nhau.
- Tập trung vào giá trị → khuyến khích trao đổi và gom nhóm functional requirement
  để bàn giao.

### Limitations
- Story **không tự chứa đủ chi tiết** — phải bổ sung qua conversation và modelling
  thêm; với nhu cầu phức tạp cần kèm acceptance criteria và mô hình.
- Cần quản lý traceability khi số lượng story lớn.

## Ràng buộc khi viết

- Mỗi story = **một** giá trị cho **một** stakeholder cụ thể (Who rõ ràng, không
  "user").
- Why phải là **lợi ích/giá trị**, không lặp lại What.
- Không nhồi nhiều feature vào một story → tách nhỏ.
- Acceptance criteria viết ở dạng **testable** (pass/fail hoặc Given/When/Then).
