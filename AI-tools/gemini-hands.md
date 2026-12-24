## Giới thiệu

https://github.com/luckfu/gemini-hands/blob/main/README.md


### Hướng dẫn setup trên môi trường Linux VPS với build từ source code
```
1. Tải golang
Truy cập và kiểm tra version mới nhất https://go.dev/dl/
curl -LO https://go.dev/dl/go1.27.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz
rm -f go1.27.5.linux-amd64.tar.gz
go version

2. Tạo CloudFlare tunnel 
Truy cập https://one.dash.cloudflare.com/
Networks -> Tunnels -> bấm Create a tunnel -> Nhập thông tin yêu cầu -> Chạy lệnh yêu cầu và chọn Install as service
Tunnels -> dấu ... -> Configure -> Add route -> điền thông tin domain, service URL

3. Build mã nguồn
git clone https://github.com/luckfu/gemini-hands.git
cd gemini-hands
make build
./bin/gemini-hands init --connect cloudflare --public-url https://domain --port 7676 --workspace /workspace

4. Cấu hình Systemd
cat << 'EOF' | sudo tee /etc/systemd/system/gemini-hands.service
[Unit]
Description=Gemini Hands MCP Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=aiworker
Group=aiworker
WorkingDirectory=/opt/workspace
ExecStart=/usr/local/bin/gemini-hands serve
Restart=always
RestartSec=5
Environment=HOME=/home/aiworker

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now gemini-hands
sudo systemctl status gemini-hands

5. Cấu hình kết nối Gemini
https://gemini.google.com/customize/connectors
Custom -> https://domain/mcp -> Mục Authorize chọn Owner password bước 3

6. Hướng dẫn sử dụng để tối ưu code
A. Mỗi lần khởi động phiên đọc : workspace_context -> Trả về : AGENTS.md / CLAUDE.md -> danh sách skills mới nhất

B. Dùng code_outline trước read_file -> Khi tìm hiểu repo lớn, bảo Gemini gọi code_outline trước để lấy sơ đồ class/hàm kèm số dòng (Lstart-Lend), sau đó chỉ dùng read_file với StartLine/EndLine để đọc đúng đoạn cần sửa

C. Dùng edit_file thay vì write_file: Luôn ưu tiên edit_file (chỉ thay thế đúng khối Target → Replacement) để nhanh, an toàn và không tốn token viết lại cả file

D. Bám sát tiến độ bằng manage_plan: Với task dài nhiều bước, bảo Gemini cập nhật checklist qua manage_plan (trạng thái pending / in_progress / done và Findings). Bạn có thể mở [https://domain/mcp/web/](https://domain/mcp) để theo dõi trực tiếp checklist, bộ nhớ tạm và 200 lần gọi tool gần nhất.

7. Cách setup Convention & Agent Skills cho gemini-hands
Theo README, gemini-hands chỉ nhận diện đúng 2 loại cấu hình đặt trong thư mục gốc workspace (/opt/workspace):
A. File quy ước chung: AGENTS.md hoặc CLAUDE.md
Đặt ngay tại /opt/workspace/AGENTS.md (hoặc CLAUDE.md). Mỗi lần workspace_context được gọi, server sẽ nhúng trực tiếp tối đa 16 KB nội dung file này vào cho Gemini.

# Project Conventions

- Workspace: /opt/workspace (Rocky Linux 9, user: aiworker, không có sudo).
- Luôn gọi `code_outline` trước khi đọc toàn bộ file lớn.
- Khi sửa file đã tồn tại, ưu tiên `edit_file` thay vì `write_file`.
- Không tự ý chạy lệnh destructive (rm -rf, git reset --hard) khi chưa có xác nhận.

B. Agent Skills: .agents/skills/<ten-skill>/SKILL.md
gemini-hands chỉ quét đúng đường dẫn <workspace>/.agents/skills/*/SKILL.md (nó bỏ qua .claude/skills, .opencode/skills hay skills/ ở thư mục gốc)
Cấu trúc thư mục chuẩn:
/opt/workspace/
├── AGENTS.md
└── .agents/
    └── skills/
        └── deploy-check/
            └── SKILL.md

Mỗi file SKILL.md bắt buộc có YAML frontmatter ở đầu gồm name và description (một dòng ngắn gọn — server chỉ index phần này để tiết kiệm token; khi cần dùng, Gemini sẽ tự gọi read_file để đọc phần thân bên dưới):
---
name: deploy-check
description: Kiểm tra log, healthz và cấu hình trước khi deploy hoặc restart service.
---

# Quy trình kiểm tra

1. Dùng `run_command` kiểm tra `git status` và `git diff --stat`.
2. Chạy unit test tương ứng trong thư mục dự án.
3. Báo cáo tóm tắt các file đã thay đổi và lỗi (nếu có) trước khi đề xuất restart.

Lưu ý: Tối đa 200 skill; mỗi skill chỉ nên giữ name và description ngắn gọn để phần index nằm gọn trong giới hạn 8 KB của initialize và 56 KB của workspace_context.

8. Cấu trúc chuẩn của một SPEC.md
# SPEC: [Tên tính năng / Task]

## 1. Mục tiêu (Goal)
- Giải quyết vấn đề gì trong 1-2 câu.

## 2. Phạm vi (Scope & Out of Scope)
- **In scope:** Những gì bắt buộc làm.
- **Out of scope:** Những gì TUYỆT ĐỐI không đụng vào / chưa làm ở đợt này.

## 3. File & Kiến trúc liên quan (Files & Architecture)
- Liệt kê đường dẫn file sẽ tạo mới hoặc chỉnh sửa.
- Giao diện hàm / API contract / format dữ liệu input-output (nếu có).

## 4. Yêu cầu chi tiết (Requirements)
- Đánh số từng yêu cầu cụ thể, có điều kiện biên (edge cases) nếu quan trọng.

## 5. Ràng buộc kỹ thuật (Constraints)
- Ngôn ngữ, version thư viện, OS/môi trường chạy, chuẩn bảo mật hoặc quy ước repo.

## 6. Tiêu chí nghiệm thu (Acceptance Criteria / Verification)
- Cách AI tự kiểm chứng bằng lệnh terminal (test, build, curl, lint...).
- Đầu ra mong đợi để coi như hoàn thành.
```