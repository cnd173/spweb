---
layout: post
title: "Vì sao kịch bản nên là nguồn duy nhất"
date: 2026-08-27 13:47:24 +0700
description: "Kịch bản, breakdown và lịch quay dễ lệch nhau khi nằm ở ba file riêng. Bài này nói về cách một scene id ổn định giữ chúng khớp và báo khi lệch."
tags: ["kịch bản", "breakdown", "lịch quay", "quy trình sản xuất"]
---
Buổi tối bạn sửa cảnh 42. Bạn đổi một câu thoại, rồi đổi đạo cụ nhân vật cầm ở đầu cảnh từ bật lửa sang một hộp diêm cũ cho hợp với thời điểm phim hơn. Ba tuần sau ở hiện trường, tổ đạo cụ vẫn mang theo bật lửa, vì bảng breakdown họ cầm được xuất từ trước khi bạn sửa cảnh đó.

Không ai làm sai cả. Kịch bản nằm ở một file, breakdown ở một bảng tính khác, lịch quay lại ở một file khác nữa. Mỗi lần sửa kịch bản, bạn phải nhớ đi sửa từng chỗ còn lại. Nếu quên, có khi ra tới hiện trường mới biết.

Singularity Pencil gom bảy giai đoạn vào chung một file `.sp`: Write, Rewrite, Visualize, Storyboard, Breakdown, Plan và Shoot. Bạn không phải xuất dữ liệu qua lại giữa nhiều phần mềm rời.

Các giai đoạn đó khớp với nhau nhờ scene identity. Mỗi cảnh có một id ổn định, gắn ngay từ lúc bạn gõ scene heading ở Write, và id này không đổi khi bạn chèn thêm hay xoá cảnh phía trước nó. Plan dùng đúng id đó khi xếp lịch quay. Shoot lấy dữ liệu thẳng từ Breakdown và Plan, nên bạn không phải nhập lại.

Singularity Pencil không tự viết lại lịch quay mỗi khi bạn sửa kịch bản. Việc đó vẫn của bạn. Phần mềm báo cho bạn chỗ lệch. Nếu bạn xoá một cảnh ở Write sau khi Plan đã lên lịch cho nó, Shoot báo cụ thể id nào trong lịch không còn khớp Breakdown. Nếu bạn chỉ sửa nội dung một cảnh đã kiểm tra xong, Breakdown chuyển cảnh đó về trạng thái "Cần kiểm tra". Nhờ vậy bạn biết chỗ cần xem lại trước khi mang bảng ra hiện trường.

Đồng bộ và báo lệch là hai việc khác nhau. Đồng bộ là tự sửa thay bạn. Báo lệch là giữ nguyên id của một cảnh từ lúc bạn gõ scene heading ở Write cho tới lúc AD cầm tờ lịch quay ở Shoot, và lên tiếng khi hai đầu không còn khớp nhau. Singularity Pencil làm việc thứ hai.

Singularity Pencil hiện chưa phát hành công khai, chưa có bản để tải về. Bài này mô tả những gì đang chạy trong bản dựng hiện tại và không hứa gì cho một bản ra mắt.

Khi cần đưa file cho AD hay tổ đạo cụ xem trước khi ra hiện trường, cách làm hôm nay là lưu `.sp` rồi gửi file đó đi. Việc nhiều người cùng làm trên một bản đang chạy hiện chưa mở.

Cảnh bạn viết ở Write cũng chính là cảnh hiện lên trên bảng breakdown, trên shot list và trên tờ lịch quay AD cầm ở hiện trường. Không ai phải chép tay lại, nên bớt được những lần gõ nhầm số cảnh.

Cập nhật ngày 29/12/2026 theo tình trạng app hiện tại.

Nội dung có sự hỗ trợ của AI, được soát tự động trước khi đăng.
