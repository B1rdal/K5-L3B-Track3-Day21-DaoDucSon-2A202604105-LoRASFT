# LAB 21 · Báo cáo (1 trang)

Nhóm: ĐÀO ĐỨC SƠN — 2A202604105 · Máy: Google Colab Tesla T4 (FP16) · Adapter: live, tự huấn luyện
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DaoDucSon-2A202604105-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Google Drive — Lab21-DaoDucSon](https://drive.google.com/drive/folders/1ZdbbYu08gEhmV-kWa8biNDhUTmzhMnXw?usp=sharing). Công cụ AI đã dùng: ChatGPT (chuẩn bị notebook, xử lý lỗi, hướng dẫn thực nghiệm và tổng hợp kết quả thực tế).

## 1 · Mask audit
Ở mẫu A-0002, chỉ 37/1194 token (3,10%) của quyết định cuối và token kết thúc được tính loss. Tool result và toàn bộ ngữ cảnh trước đó không mang loss vì là thông tin đầu vào; không nên dạy model tự tạo observation. Prompt inference là prefix của row huấn luyện, trong khi render cả trajectory chỉ đúng ở 1/4 lượt.

## 2 · Train
Config: r=16, α=32, all-linear, dropout=0.05, lr=2e-4, 1 epoch, effective batch=8, seed=21. Từ 1058 trajectory, giữ 782 lượt PASS và 727 sau khử trùng; chọn contract A, tạo 1040 row quyết định, kiểm tra không trùng task_id dev. Huấn luyện 130 bước trong 708,1 giây (11,8 phút), với 10.092.544 tham số trainable và 3,08% token supervised. Loss ghi nhận giảm từ 0,6456 (bước 5) xuống 0,0037 (bước 130); loss thấp không tự chứng minh khả năng hoàn thành task chưa gặp.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base | zero | 0.15 | 9032 |
| base (prompt tốt nhất) | few | 0.35 | 10898 |
| adapted | zero | 0.95 | 3068 |
| regression: SQL | few, base → adapted | 0.15 → 0.30 | 1679 → 1275 |

Kết luận: trên 20 task tool và 20 task SQL, mỗi task chạy 3 lượt, adapter giúp pass^3 của tool tăng 60 điểm phần trăm so với baseline few-shot mạnh nhất, đồng thời giảm khoảng 71,8% token/lượt giải được. SQL không được huấn luyện nhưng pass^3 tăng 15 điểm phần trăm, không ghi nhận suy giảm trên tập đo này. Mọi run đều live trên cùng tập ID theo từng contract.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF), cùng 5 task | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

GGUF chứa chat template, chạy lại cùng 5 task đầu của dev với k=3 và đạt pass^3=1.00 ở cả ba định dạng, không giảm so với HF trên đúng tập con này. Q4_K_M giảm khoảng 67% kích thước so với F16; do thời gian chạy CP4 dài, dùng tập con chung thay vì toàn bộ 20 task CP3.

## 5 · Điều chúng tôi chưa chắc
Chỉ đánh giá 20 task mỗi contract ở CP3, 5 task ở CP4 và một cấu hình LoRA với seed 21. Chưa thể suy rộng kết quả sang toàn bộ dev set hoặc kết luận mọi task đều giữ nguyên chất lượng sau lượng tử hóa.
