# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất Thử nghiệm nhỏ ChấmNhanh 3 tháng với 10 trung tâm, giá 3.900.000 đồng/tháng gồm 600 bài và 5.500 đồng/bài vượt hạn mức, vì kịch bản cơ sở có NPV 24 tháng +3.513 triệu nhưng kịch bản xấu NPV -3.234 triệu và hết tiền tháng 17.

- Chi phí chấm 1 bài 1.619 đồng, phần lớn là tiền gọi AI (769 đồng) và giáo viên chấm lại (600 đồng).
- Điều kiện mở rộng: doanh thu bình quân sau chia đối tác ≥ 3,95 triệu/trung tâm và churn ≤ 4,5%/tháng sau 3 tháng.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.233,8 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 | Sheet 5, D47 |

Biên gộp sau khi chia 20% cho đối tác là 55,1% (ổn); đối tác đòi tối đa 39,3% thì NPV về 0.

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: doanh thu bình quân giảm.** Giảm 20% làm NPV mất 2.906 triệu (còn 607 triệu). Rủi ro thật vì 55,1% doanh thu đến từ 25% trung tâm lớn; nếu họ bỏ đi, NPV còn -58 triệu.
- **Luật xử lý:** NẾU doanh thu bình quân sau chia dưới 3,95 triệu/trung tâm/tháng hoặc 2 trung tâm lớn hủy gói, TRONG 2 tháng liên tiếp trên ít nhất 10 trung tâm, THÌ dừng ký trung tâm mới, phỏng vấn trung tâm đã rời và thiết kế lại gói trung tâm lớn. KHÔNG THÌ không giảm phí vượt dưới 4.858 đồng/bài và không tăng tỷ lệ chia đối tác quá 20%.
- **Mức cảnh báo theo dõi:** biên gộp ≥ 44,7%; CAC ≤ 16,45 triệu; chi phí cố định ≤ 330 triệu/tháng; tỷ lệ chia đối tác ≤ 39,3%.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
