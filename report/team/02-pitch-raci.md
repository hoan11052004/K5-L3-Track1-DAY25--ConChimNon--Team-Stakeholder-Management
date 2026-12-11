# Bài 2 · Pitch kết luận trước và RACI

> **ConChimNon · Dự báo suất ăn căng tin.** Bài này nối tiếp [bài 1](01-stakeholder.md): nhóm xin quản lý căng tin duyệt thử dự báo tại một quầy trong hai tuần. Dự án đang ở giai đoạn ý tưởng nên **chưa có số đo**; phần bằng chứng là kế hoạch đo và nguồn dữ liệu.

## Stakeholder chính

- **Người / vai trò:** Quản lý căng tin. Đây là người có quyền duyệt quầy thử, bố trí công cho trưởng ca và quyết định có dùng chính thức hay không (Quản lý chặt · Champion 1 ở bài 1).
- **Mối lo chính:** dự báo làm suất dư giảm vì bếp nấu thiếu chứ không phải vì dự báo đúng. Quầy sẽ hết món sớm, sinh viên đến muộn không mua được rồi phàn nàn với quản lý, căng tin mất doanh thu. Quản lý vừa chịu chi phí suất dư vừa chịu trách nhiệm về chất lượng phục vụ, nên một chỉ số "giảm suất dư" đứng riêng không đủ để họ tin.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất thử dự báo số suất trưa tại **một quầy trong hai tuần**. AI chỉ gợi ý, **bếp trưởng vẫn chốt lượng nấu**, và nhóm tạm dừng ngay khi tình trạng hết món sớm tăng lên.
- **Lý do:** (1) Hiện bếp ước lượng theo kinh nghiệm và không ghi lại căn cứ, nên chưa ai biết suất dư hay hết món đến từ đâu. (2) Chỉ thử một quầy, bếp trưởng giữ quyền chốt nên rủi ro nhỏ và quay lại cách cũ được ngay hôm sau. (3) Nhóm đo cùng lúc suất dư và lượt khách còn hỏi mua sau khi hết món, nên "ít dư vì nấu thiếu" sẽ hiện ra trên số liệu.
- **Bằng chứng (kế hoạch đo, chưa có số):** Dự báo học từ tệp bán hàng gồm ngày, món, số suất bán (xin quản trị hệ thống bán hàng xuất), thực đơn và lịch học. Một tuần trước đợt thử, trưởng ca ghi phiếu theo cách nấu hiện tại để lấy **số nền**: số suất nấu, số bán, suất dư, giờ hết món, lượt khách còn hỏi mua. Trong hai tuần thử, phiếu ghi thêm số AI gợi ý và số bếp trưởng chốt. Cuối mỗi tuần, nhóm so với số nền ba chỉ số: suất dư trung bình mỗi ngày, số ngày hết món trước cuối ca, lượt khách còn hỏi mua sau khi hết món.
- **Việc cần quyết định:** Xin **quản lý căng tin** quyết định **trước tuần ghi số nền**: (a) duyệt quầy thử và hai tuần thử; (b) cho trưởng ca ghi phiếu cuối mỗi ca trưa; (c) đồng ý để nhóm gửi yêu cầu xuất tệp bán hàng tối thiểu tới quản trị hệ thống.

**Phản biện có khả năng gặp:** "Nếu AI gợi ý thấp, quầy hết món và sinh viên phàn nàn thì ai chịu? Tôi không muốn đổi suất dư lấy lời phàn nàn."

**Câu trả lời:** Bếp trưởng vẫn chốt lượng nấu và được nấu cao hơn gợi ý bất cứ khi nào thấy cần, nhất là vào ngày trường có sự kiện; bếp chỉ cần ghi lý do để nhóm sửa dự báo. Nhóm đặt **ngưỡng dừng** trước khi thử: nếu lượt khách còn hỏi mua sau khi hết món cao hơn mức trung bình của tuần số nền trong hai ngày liên tiếp, nhóm tắt gợi ý và bếp quay về cách cũ từ bữa hôm sau. Cuối mỗi tuần, quản lý nhận một bảng ngắn gồm cả ba chỉ số, không chỉ riêng suất dư.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

Vai trò trong team: **Trưởng nhóm**, **PM** (phụ trách đợt thử và báo cáo), **Kỹ sư dữ liệu/AI** (dữ liệu và mô hình dự báo).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt đề xuất thử: quầy, thời gian, ba chỉ số đo và ngưỡng dừng | PM | Trưởng nhóm | Quản lý căng tin, bếp trưởng | Trưởng ca |
| Lập mẫu tệp xuất tối thiểu (ngày, món, số suất), làm sạch dữ liệu và dựng dự báo | Kỹ sư dữ liệu/AI | Trưởng nhóm | Quản trị hệ thống bán hàng | Quản lý căng tin |
| Gửi gợi ý hằng ngày trước giờ chốt nấu và thu phiếu đối chiếu cuối ca | Kỹ sư dữ liệu/AI, PM | Trưởng nhóm | Bếp trưởng, trưởng ca | Quản lý căng tin |
| Tổng hợp kết quả tuần so với số nền và gửi báo cáo | PM | Trưởng nhóm | Bếp trưởng | Quản lý căng tin, trưởng ca |
| Tạm dừng hệ thống khi chạm ngưỡng dừng hoặc dữ liệu đầu vào lỗi/thiếu | Kỹ sư dữ liệu/AI | Trưởng nhóm | Bếp trưởng | Quản lý căng tin, trưởng ca |
| Xin quyết định dùng chính thức và mở rộng ra các quầy sau hai tuần thử | PM | Quản lý căng tin | Bếp trưởng, quản trị hệ thống bán hàng | Trưởng nhóm, trưởng ca, nhà cung cấp |

**Ghi chú phân vai.**

- **C là hỏi trước khi làm, I là báo sau khi làm.** Ví dụ ở dòng tạm dừng, nhóm hỏi bếp trưởng trước vì họ là người thấy quầy hết món đầu tiên, còn quản lý và trưởng ca được báo ngay sau khi tắt gợi ý. Ngoài RACI, bếp trưởng luôn có quyền bỏ qua gợi ý ở bất kỳ bữa nào mà không cần chờ team.
- **Trưởng ca là C, không phải R:** trưởng ca ghi phiếu theo phân công của quản lý căng tin, còn việc thu và đối chiếu phiếu là việc của team (PM).
- **Dòng cuối:** PM chuẩn bị hồ sơ kết quả, còn quản lý căng tin là A vì đây là quyết định thuộc quyền của họ. Nhóm cần **quản lý căng tin xác nhận** phân vai này trong buổi xin duyệt thử. Quyền duyệt xuất dữ liệu thuộc quản trị hệ thống bán hàng nên nhóm chỉ ghi họ là C ở dòng chuẩn bị dữ liệu.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
