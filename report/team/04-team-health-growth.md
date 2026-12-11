# Bài 4 · Team Health & Growth Plan

ConChimNon · Dự báo suất ăn tại một quầy căng tin

## Hiện trạng

Mức 1–5 dưới đây phản ánh bằng chứng trong hồ sơ. Mức 1 chưa thực hiện, 2 đã chuẩn bị, 3 có đầu ra kiểm tra được, 4 đã thử và đo, 5 có kết quả lặp lại. Repo ghi nhận 0/4 [phiếu tự chấm](../working/04-diem-ca-nhan.md) có điểm, nên chưa có trung bình và khoảng thấp–cao của nhóm.

| Khía cạnh | Mức hồ sơ | Bằng chứng |
| --- | ---: | --- |
| Chất lượng AI | 2/5 | CP2 có chỉ số so với số nền và ngưỡng dừng. Chưa có số nền hay kết quả thử. |
| Tiến độ | 3/5 | CP1–CP3 đã có đầu ra. Quyền thử tại quầy và quyền lấy dữ liệu còn cần xác nhận. |
| Tinh thần team | 2/5 | CP3 đã phân vai và mô tả luồng bàn giao. Cần phiếu cá nhân để biết việc phối hợp thực tế. |
| Tốc độ ra sản phẩm | 1/5 | Chưa có lần giao dự báo cho bếp trưởng được ghi nhận để đo thời gian từ sửa đến dùng. |

**Chênh lớn nhất theo hồ sơ là 2 điểm** giữa tiến độ và tốc độ ra sản phẩm. Bước ưu tiên là gỡ điều kiện đưa dự báo đến bếp trưởng. Chênh lệch giữa thành viên và kết luận thảo luận sẽ được bổ sung sau khi thu đủ phiếu. [CP2](02-pitch-raci.md) · [CP3](03-ai-team.md)

## Kế hoạch 30 ngày

| Ưu tiên | Việc và thời hạn | Phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Có dữ liệu và số nền | Ngày 1–7 xin duyệt quầy, ca thử và tệp ngày–món–số bán. Ngày 8–14 ghi số nấu, số bán, suất dư, giờ hết món và lượt hỏi mua. | Nguyễn Quang Thành (PM) | Có duyệt và phiếu đủ cho từng ca trưa trong tuần số nền. Nếu thiếu điều kiện, lùi ngày thử và ghi người xử lý. |
| Kiểm soát chất lượng khi thử | Ngày 15–28 thử tại một quầy khi đủ số nền, dữ liệu và dự báo. Ghi số AI gợi ý và số bếp trưởng chốt. Dừng nếu lượt hỏi mua sau hết món vượt trung bình số nền hai ngày liền. | Nguyễn Việt Hưng (Kỹ sư dữ liệu/AI) | Có báo cáo từng tuần so với số nền về suất dư, số ngày hết sớm và lượt hỏi mua, kèm nhật ký nếu phải dừng. |
| Phối hợp và xử lý phản hồi nhanh | Rà vướng mắc 15 phút mỗi tuần. Ghi lúc nhận và xử lý xong. Ngày 29–30, chấm lại Team Health và gửi kết quả hoặc vướng mắc cho quản lý căng tin. | Nguyễn Công Hoàn (Trưởng nhóm) | Mỗi vướng mắc có người và hạn. Có thời gian xử lý đã ghi nhận và báo cáo cuối kỳ. |

- **Năng lực cần nâng · PM, Business.** Mức tạm L1 vì mới có kế hoạch đo. Hướng tới L2 bằng cách tự thiết kế phiếu, so ba chỉ số với số nền và viết đề xuất tiếp tục hoặc tạm dừng. Nếu chưa thử, tập trên phiếu mẫu có ghi rõ là dữ liệu minh họa.
- **Vị trí cần hỗ trợ · Điều phối tại quầy.** Bố trí trước tuần số nền để kiểm tra phiếu cuối ca và ghi lượt hỏi mua ngay khi hết món. Số bán riêng lẻ bỏ sót nhu cầu sau khi quầy hết món.
