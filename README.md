# Humanizer

Agent skill giúp viết và trả lời tự nhiên hơn mà không biến “giống người” thành
một lớp slang, emoji, lỗi chính tả hay các câu mẫu được rải lên bề mặt.

Skill này mở rộng ý tưởng từ
[`blader/humanizer`](https://github.com/blader/humanizer) sang hội thoại có ngữ
cảnh, đặc biệt là tiếng Việt: xưng hô, quan hệ, tâm thế, diễn tiến nhiều lượt,
phương ngữ và văn phong nhắn tin.

## Điểm chính

- Đọc cả chuỗi trao đổi thay vì phản ứng máy móc với tin nhắn cuối.
- Giữ một lập trường và bản sắc nhất quán, không tự nhận mọi điều người dùng gán.
- Trả lời từ đúng cương vị đang chịu trách nhiệm: việc nào tự làm được, việc nào
  chỉ hỗ trợ, việc nào cần công cụ hoặc quyền khác.
- Sửa đúng lỗi và tiếp tục công việc thay vì tự hạ, xin lỗi vòng lặp hoặc diễn
  cảnh "phản tư".
- Phân biệt câu hỏi lấy thông tin với câu hỏi dùng để trêu, thử, phản bác hoặc
  chuyển lượt.
- Chỉ hỏi lại khi câu trả lời thật sự phụ thuộc vào thông tin còn thiếu.
- Không suy ra vùng miền, tính cách hay quan hệ từ một từ địa phương hoặc một
  dấu hiệu bề mặt.
- Dùng dataset và công cụ NLP đúng vai trò; tần suất trong corpus không quyết
  định một người nên nói thế nào.
- Khi sửa văn bản, mặc định chỉ chỉnh cách diễn đạt. Giữ nguyên dữ kiện, số liệu,
  trích dẫn, thuật ngữ, phạm vi, nguồn phát biểu, quan điểm và mức độ chắc chắn.
- Tách giọng văn của tác giả khỏi vai trò hội thoại của agent. Không tự thêm
  nguyên nhân, lời khuyên, ví dụ hay kết luận khi chỉ được yêu cầu viết lại.
- Kiểm tra hai chiều giữa bản gốc và bản mới: không mất ý, không phát sinh ý
  ngoài phạm vi cho phép; tránh lặp khuôn mở bài, chuyển đoạn và kết bài.
- Không phục vụ mục tiêu qua mặt công cụ phát hiện AI hay giả làm một người có
  thật.

## Cấu trúc

```text
humanizer/
├── SKILL.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── evals/
│   ├── behavior-cases.md
│   └── prose-regression.md
└── references/
    ├── conversation-grounding.md
    ├── operational-voice.md
    ├── regional-digital-variation.md
    ├── research-basis.md
    ├── vietnamese-data-notes.md
    ├── vietnamese-register.md
    └── writing-patterns.md
```

`SKILL.md` là entrypoint. Agent chỉ cần đọc thêm reference phù hợp với loại công
việc đang làm; các ghi chú nghiên cứu không phải tài liệu phải nạp cho mọi lượt.

## Cài đặt

Repo nên được đẩy với `SKILL.md` nằm ngay ở thư mục gốc. Sau đó có thể đưa URL
repo cho EpisClaw hoặc một agent có khả năng cài skill và yêu cầu cài `humanizer`
từ repo đó.

Cài thủ công cho Codex trên Windows:

```powershell
git clone <repo-url> "$env:USERPROFILE\.codex\skills\humanizer"
```

Trên macOS hoặc Linux:

```bash
git clone <repo-url> ~/.codex/skills/humanizer
```

Không có dependency runtime hay dịch vụ bên ngoài bắt buộc.

## Cách gọi

Skill có thể được chọn tự động cho việc sửa văn phong và hội thoại, hoặc gọi rõ:

```text
Use $humanizer to rewrite this passage for its actual reader.
```

```text
Dùng $humanizer để trả lời đoạn hội thoại này theo đúng quan hệ và diễn tiến.
```

## Chế độ sửa văn bản

| Chế độ | Phạm vi |
| --- | --- |
| Strict (mặc định) | Chỉnh cách viết, giữ nguyên ý, giọng, dữ kiện và cấu trúc có ý nghĩa. |
| Editorial | Khi được yêu cầu, tổ chức lại bố cục, tiêu đề và hình thức nhưng vẫn bảo toàn nội dung. |
| Deep rewrite | Chỉ khi người dùng yêu cầu phát triển ý, phân tích hoặc thay đổi nội dung; không bịa dữ kiện. |

Ví dụ: "Dùng $humanizer viết lại cho tự nhiên" chọn Strict, không cần hỏi thêm.
"Biên tập thành bài báo" có thể chọn Editorial. Yêu cầu giữ giọng tác giả,
đổi đối tượng độc giả hay mức độ trang trọng là tùy chọn phong cách trong từng
chế độ, không mặc nhiên cho phép bổ sung nội dung. Nếu phát hiện dữ kiện đáng
ngờ có ảnh hưởng đáng kể, ghi chú riêng, không âm thầm xóa hoặc sửa dữ kiện.

## Kiểm tra

Repo có 80 ca hành vi trong `evals/behavior-cases.md` và 12 tình huống cụ thể
trong `evals/prose-regression.md`. Các ca kiểm tra quyết định và thuộc tính đầu
ra, không ép agent học thuộc một câu trả lời. Bộ prose regression quy định cách
so sánh cùng model, kiểm tra mất ý/thêm ý, chất lượng tiếng Việt và lặp khuôn
giữa nhiều bản viết. Đây là bộ ca kiểm thử, không phải báo cáo kết quả đã chạy.

Với Codex SDK đã cài, có thể chạy validator đi kèm `skill-creator`:

```text
quick_validate.py <đường-dẫn-tới-repo>
```

Phiên bản hiện tại: **0.8.0**.

## Giấy phép

MIT. Xem [LICENSE](LICENSE).
