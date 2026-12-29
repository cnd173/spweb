---
layout: post
title: "Vì sao file .sp mở được bằng thứ khác"
date: 2026-08-26 20:46:38 +0700
description: "File .sp thực chất là một file ZIP nên mở được bằng công cụ khác. Chúng tôi chủ ý chọn như vậy."
tags: ["định dạng file", "local-first", "tương thích ngược", "giấy phép mở"]
---
Một ngày nào đó, bạn mở lại file kịch bản cũ để tìm một cảnh viết ba năm trước. Phần mềm hồi đó đã ngừng cập nhật. File vẫn còn nhưng không có gì đọc được nó. Ai từng đổi máy tính, đổi phần mềm viết kịch bản hay chờ mãi một bản cập nhật đều có thể gặp chuyện này.

`.sp` được thiết kế để tránh tình huống đó.

Một file `.sp` là một file ZIP chứa dữ liệu dự án. Bạn không cần công cụ chuyên dụng để xem bên trong, vì trình giải nén bình thường cũng mở được. Chúng tôi chọn cách này để dữ liệu của bạn không bị khoá trong một định dạng mà chỉ một phần mềm đọc được.

Với font thì ngược lại: `.sp` không nhúng font của bên thứ ba vào file. File chỉ lưu profile, hash và tham chiếu tới font có sẵn trên máy bạn. Vì vậy khi gửi file cho người khác, bạn không phát tán bản sao của font mình đã mua giấy phép. Quyền sử dụng font vẫn thuộc về người sở hữu nó.

Mỗi file mang một document id giữ nguyên suốt vòng đời dự án, cùng các trường tuỳ chọn tương thích ngược. Khi công cụ có tính năng mới, file bạn lưu từ trước đó vẫn mở được bình thường.

`.sp` nhập và xuất được Fountain và FDX, hai định dạng người viết kịch bản đã quen dùng từ trước khi công cụ này ra đời. Bạn xuất PDF khi cần bản in có phân trang cho buổi đọc, và xuất DOCX khi biên tập muốn ghi chú bằng công cụ khác.

Việc lưu file theo hướng local-first. Autosave chạy trên IndexedDB ngay trên máy bạn, và cơ chế lưu dùng Yjs. Dữ liệu nằm ở máy bạn trước, không phụ thuộc vào việc có máy chủ nào đang chạy hay không. Cộng tác trực tuyến hiện chưa mở, vì việc nhiều người cùng sửa chưa kiểm xong trên máy chủ thật. Muốn chia sẻ dự án lúc này, bạn lưu file `.sp` rồi gửi cho người cần xem. Gửi theo cách này thì không có máy chủ nào của chúng tôi đứng giữa bạn và người nhận. Riêng ở bản thí điểm kín, bạn có thể tự bật đồng bộ bằng tài khoản Google: file `.sp` lưu trên Google Drive của bạn, còn máy chủ của chúng tôi giữ thông tin phiên bản.

Mã nguồn của công cụ này theo giấy phép MIT. Riêng chuyện định dạng file thì bạn tự kiểm được ngay: mở một file `.sp` bằng trình giải nén bình thường.

Sản phẩm chưa phát hành công khai. Chưa có bản tải về, bảng giá hay ngày ra mắt cụ thể. "Singularity Pencil" hiện là tên tạm, chưa qua thẩm định nhãn hiệu. Bài này nói về cách file được thiết kế và không hứa ngày bạn dùng được sản phẩm.

Cập nhật ngày 29/12/2026 theo tình trạng app hiện tại.

Nội dung có sự hỗ trợ của AI, được con người duyệt.
