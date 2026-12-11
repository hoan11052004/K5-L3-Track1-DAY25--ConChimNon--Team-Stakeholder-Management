# Bài 3 · Thiết kế AI team

> **ConChimNon · Dự báo suất ăn căng tin.** Các vai trò "có" lấy từ RACI ở [bài 2](02-pitch-raci.md). Nhu cầu sau 6 tháng là giả định: quản lý căng tin cho dùng chính thức sau hai tuần thử. Nếu không được duyệt, nhóm không bổ sung vị trí 3.

- **Giai đoạn dự án:** ý tưởng, đang xin thử tại một quầy trong hai tuần.
- **Kiến trúc: tập trung.** *Nhu cầu phối hợp:* PM và kỹ sư phải khớp nhau mỗi ngày, vì gợi ý gửi trước giờ chốt nấu và phiếu về cuối ca. *Lợi ích:* dùng chung một mẫu phiếu, một ngưỡng dừng, căng tin chỉ có một đầu mối. *Hạn chế:* đội ở xa quầy nên dễ bỏ sót lý do hết món; nhóm bù bằng người điều phối có mặt giờ trưa (vị trí 1).
- **Loại team: stream-aligned**, vì đội phục vụ trọn một dòng việc cho một người dùng là bếp trưởng, chưa có đội nào khác cần nền tảng chung.
    - **Đầu ra:** số suất gợi ý mỗi ngày và báo cáo tuần. Mục tiêu là giảm suất dư mà lượt khách còn hỏi mua không tăng so với tuần số nền.
    - **Phạm vi:** từ nhận tệp bán hàng đến đối chiếu phiếu cuối ca, gồm cả việc tắt gợi ý khi chạm ngưỡng dừng. Lượng nấu vẫn do bếp trưởng chốt.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph CT["Căng tin"]
        QT["Quản trị hệ thống bán hàng"]
        TC["Trưởng ca"]
        BT["Bếp trưởng"]
        QL["Quản lý căng tin"]
    end
    subgraph TEAM["Team ConChimNon"]
        TN["Trưởng nhóm · CÓ"]
        PM["PM · CÓ"]
        KS["Kỹ sư dữ liệu/AI · CÓ"]
        DP["1. Điều phối tại quầy · THIẾU"]
        CV["2. Cố vấn vận hành bếp · THIẾU"]
        TH["3. Kỹ sư tích hợp · CẦN SAU"]
    end
    TN --> PM
    TN --> KS
    QT -->|tệp bán hàng| KS
    KS -->|số suất gợi ý| BT
    TC -->|phiếu cuối ca| DP
    DP -->|phiếu đã soát| PM
    PM -->|báo cáo tuần| QL
    CV -.->|giải thích món và sự kiện| KS
    TH -.->|tự động lấy dữ liệu| KS
    classDef thieu fill:#fff3cd,stroke:#b8860b,color:#333,stroke-dasharray:5 4
    class DP,CV,TH thieu
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| Trưởng nhóm | Có · Nguyễn Công Hoàn | Cần có | Chịu trách nhiệm cuối, quyết định tạm dừng |
| PM | Có · Nguyễn Quang Thành | Cần có | Điều hành đợt thử, báo cáo tuần |
| Kỹ sư dữ liệu/AI | Có · Nguyễn Việt Hưng | Cần có, nhiều quầy | Dựng dự báo, gửi gợi ý, tắt khi có lỗi |
| Điều phối tại quầy | **Thiếu** | Cần có, luân phiên | Giúp ghi và soát phiếu, hỏi lý do bếp sửa số |
| Cố vấn vận hành bếp | **Thiếu** | Cần có, hằng tháng | Giải thích món thay thế, sự kiện và cách chia suất |
| Kỹ sư tích hợp | Chưa cần | **Còn thiếu** | Nối hệ thống bán hàng để thay tệp xuất tay |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí · thời điểm | Cách bổ sung | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Điều phối tại quầy · trước tuần ghi số nền | **Tự tuyển** một sinh viên bán thời gian, làm giờ trưa | Nhóm chưa có số đo. Phiếu ghi thiếu thì không có số nền, ngưỡng dừng cũng vô dụng. Không ai bù lại được số liệu của ca đã qua. |
| 2 | Cố vấn vận hành bếp · trong hai tuần thử | **Hợp tác** với bếp trưởng một quầy khác (giả định, cần hỏi quản lý căng tin), mỗi tuần một buổi | Có phiếu rồi mới có gì để giải thích. Cần người ngoài quầy thử nhận xét vì bếp trưởng ở đây vừa chốt lượng nấu vừa đánh giá gợi ý. |
| 3 | Kỹ sư tích hợp dữ liệu · sau khi được duyệt dùng chính thức | **Thuê ngoài** theo gói, có bàn giao | Một quầy dùng tệp xuất tay là đủ. Thuê trước khi được duyệt sẽ phí tiền nếu căng tin dừng; mở nhiều quầy thì xuất tay không kịp. |
