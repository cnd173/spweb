---
layout: post
title: "Chúng tôi đang ở đâu, và còn thiếu gì"
date: 2026-08-26 19:50:51 +0700
description: "Bản nội bộ 0.1.0-rc1: phần đã chạy được, phần chưa xong hoặc chưa mở, và vì sao chưa hứa ngày ra mắt nào."
tags: ["trạng thái", "phát hành", "tính năng"]
---
Bản đang chạy nội bộ vẫn mang số hiệu 0.1.0-rc1. Đây là bản dựng thử nghiệm, chưa ký số. Singularity Pencil chưa phát hành công khai, chưa có bản tải về cho người ngoài công ty và chưa có bảng giá. Ngày ra mắt chưa chốt, nên bài này không hứa ngày nào.

Phần đã chạy được trong bản rc1:

Trình soạn kịch bản dựng trên Tiptap/ProseMirror, nhận đủ các loại dòng của một kịch bản phim (action, dialogue, character, parenthetical, transition). Bạn chuyển loại dòng bằng Tab hoặc Enter, không cần chọn menu. Gõ tiếng Việt bằng bộ gõ (IME) hoạt động trong khung soạn thảo; bộ kiểm tự động có phủ ca gõ tiếng Việt dạng precomposed.

Nhập và xuất được Fountain và FDX, để không khóa người dùng vào một định dạng riêng. Xuất được PDF và DOCX để in hoặc gửi đọc. Beat Board, Outline và Characters giúp theo cấu trúc và nhân vật song song với bản thảo.

File dự án lưu ở định dạng `.sp`, là một file ZIP chứa dữ liệu dự án. File không nhúng font của bên thứ ba, chỉ lưu profile, hash và tham chiếu tới font có sẵn trên máy người dùng. Autosave chạy trên IndexedDB. Việc lưu theo hướng local-first bằng Yjs: dữ liệu nằm trên máy trước, không phụ thuộc vào việc có máy chủ nào đang chạy hay không.

Bản desktop dựng bằng Electron, có hộp thoại mở/lưu file gốc của hệ điều hành và tự gắn đuôi `.sp`. Storyboard theo từng cảnh là một image board: mỗi cảnh có các shot card kèm title/prompt/notes/status, sắp xếp lại được, nhận ảnh import/kéo-thả/dán, và import shot thẳng từ Visualize. Rewrite là một workspace soạn thảo riêng: bản gốc giữ nguyên không sửa được, bản viết lại nằm cạnh nó trong cùng editor, mỗi lần lưu là một mốc không ghi đè. Ba tác vụ chính là Workspace, Compare và Notes; Scene Variations, AI Rewrite và Consistency Check nằm trong nhóm công cụ mở rộng. Đưa bản viết lại về bản chính là một thao tác riêng, có tạo mốc phục hồi trước. Breakdown chia 15 hạng mục sản xuất và xuất được ra CSV. Story Graph trình bày cấu trúc truyện dưới dạng đồ thị.

Series là một workspace riêng cho phim nhiều tập, gồm phần thông tin chung của cả series (tiền đề, mạch truyện, thời lượng mặc định), các tab mùa và danh sách tập. Mỗi tập có trạng thái, logline và thời lượng riêng, và trỏ tới một tài liệu kịch bản độc lập. Trần hiện tại là 100 mùa và 500 tập mỗi mùa. Story Guide là lộ trình chín chặng có checkpoint, đi từ ý tưởng lõi, chủ đề và xung đột, nhân vật, logline, cấu trúc, synopsis, outline, tới bản thảo đầu và bản viết lại.

Xuất bản có workspace riêng. Bạn chọn phần nào của dự án được xuất theo preset (kịch bản PDF, hồ sơ dự án, bảng tính sản xuất, gói chia sẻ, các gói riêng cho từng khâu như Breakdown hay Quay) hoặc tự đặt. Định dạng xuất gồm HTML, Markdown, PDF, DOCX, XLSX, CSV, Fountain, FDX và một bản HTML chỉ đọc.

Giao diện có tám ngôn ngữ, đổi ngay trong ứng dụng. Ngoài tiếng Việt và tiếng Anh, sáu thứ tiếng còn lại (Tây Ban Nha, Trung giản thể, Nhật, Hàn, Hindi, Nga) là bản dịch máy, chưa có người bản ngữ kiểm. Ngôn ngữ kịch bản đặt riêng theo từng dự án, tách khỏi ngôn ngữ giao diện. Bố cục trang kịch bản có bốn hồ sơ theo khu vực: US/Hollywood (mặc định), Japan (Kido 2026), Mainland China (Xia Yan Cup 2026) và Korea (KOFIC 2026). Chỗ nào giải thưởng không công bố số đo trang cụ thể, sản phẩm ghi rõ đó là mốc do chúng tôi tự dựng và không trình bày như yêu cầu chính thức của ban tổ chức.

Phần chưa xong hoặc chưa mở:

Cộng tác trực tuyến, tức nhiều người cùng sửa một kịch bản qua mạng, hiện chưa mở. Phía client đã viết xong nhưng phần này chưa kiểm xong trên máy chủ thật. Cách chia sẻ bây giờ là lưu file `.sp` rồi gửi cho người kia.

Bản web hosted đang chạy thật dưới dạng thí điểm kín ở `sp.cdsfilms.com`, dành cho vài người được mời và khóa bằng mật khẩu từ 30/08/2026. Đó chưa phải bản phát hành công khai, và các mục còn thiếu trong phần này vẫn còn nguyên. Ở bản thí điểm, đăng nhập Google và đồng bộ dự án theo tài khoản đã chạy. Việc nhiều người cùng sửa một kịch bản thì chưa mở, như đã nói ở trên.

"Singularity Pencil" hiện là tên tạm. Tên này chưa qua thẩm định nhãn hiệu và có thể đổi trước khi phát hành.

Bản desktop chưa ký số và notarize xong. Thiếu bước này, hệ điều hành sẽ cảnh báo "ứng dụng không rõ nguồn gốc" khi mở lần đầu. Smoke chức năng cho bản web hosted (onboarding, nhập/xuất, round-trip `.sp`, hành vi ngoại tuyến) cũng chưa chạy; lượt smoke đã làm chỉ phủ khả năng truy cập, độ mới của bundle và các header. Bản iOS chưa bắt đầu: trong repo mới chỉ có tài liệu phạm vi cho Phase 3, chưa có dòng mã nào để dùng thử.

Mã nguồn theo giấy phép MIT. Phần AI trong sản phẩm theo mô hình BYOK (bring your own key): người dùng tự cắm khóa API của họ, và chúng tôi không cung cấp AI miễn phí hay không giới hạn kèm sản phẩm.

Chưa có mức giá nào, nhưng ranh giới giữa phần miễn phí và phần bán đã chốt ngày 29/08/2026. Bản cài đã ký số và notarize là phần miễn phí. Nếu bán bản đó, người không trả tiền sẽ phải chọn giữa một cảnh báo "ứng dụng không rõ nguồn gốc" và việc tự dựng từ mã nguồn, trong khi người viết kịch bản thì không tự dựng từ mã nguồn. Phần dự kiến bán là khâu vận hành: sao lưu ngoài máy và lịch sử phiên bản dài hạn, cộng tác trên máy chủ, hỗ trợ cho đội sản xuất, kênh cập nhật có quản lý cho tổ chức, và tư vấn tự triển khai. Kèm theo là một cam kết chúng tôi không rút lại: nếu dự án ngừng bảo trì, không bản thảo nào bị mắc kẹt. Mã nguồn theo MIT, file `.sp` nằm trên máy người dùng và xuất được ra những định dạng công cụ khác đọc được.

Bài này ghi lại tình trạng tại ngày cập nhật bên dưới: phần nào chạy được, phần nào chưa mở và vì sao. Danh sách này sẽ còn thay đổi.

Cập nhật ngày 29/12/2026 theo tình trạng app hiện tại.

Nội dung có sự hỗ trợ của AI, được con người duyệt.
