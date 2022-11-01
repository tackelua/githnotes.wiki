Mặc dù đặt tiêu đề bài viết là Google cloud functions vs Firebase cloud functions nhưng mình muốn nói qua một số cloud functions mà mình đã thử vào một ngày lang thang tìm hiểu một số dịch vụ cloud functions để phục vụ cho dự án cá nhân.

Bài viết nhằm mục đích ghi lại những gì mình đã tìm hiểu và nhận định của mình.

# Cloud functions

## Cloudflare Workers

Đầu tiên mình tìm được một dịch vụ miễn phí khá là ưng ý đó là `Cloudflare Workers`. Việc setup rất đơn giản và thuận tiện. Nó đi kèm theo với một database đơn giản chính là `KV` (mình đoán nó là viết tắt của `key-value`). Việc làm quen cũng không có gì khó khăn mặc dù trang docs của nó mình đánh giá chỉ ở mức trên trung bình.

Vì nó khá đơn giản nên đây cũng vừa là điểm mạnh nhưng cũng chính là điểm yếu của nó. Ban đầu mình dùng Workers kèm với KV làm database, nhưng sau đó đã chuyển sang Firebase làm database vì trước đó mình đã quen thuộc với Firebase Realtime Database rồi vì nó support dạng key-object tốt hơn key-value của Workers.

Vậy là mình dùng một nữa bên này và một nữa bên kia cho dự án cá nhân của mình.Đó bắt đầu cơ duyên tìm dần chuyển sang tìm hiểu Firebase cloud functions.

Sơ lược về thằng này vậy thôi, mình sẽ có bài viết cụ thể về nó sau.

## Firebase cloud functions

Bắt đầu với Firebase cloud functions, bạn cần add thẻ thanh toán quốc tế vào tài khoản Google. Và rồi nó sẽ đưa bạn đến Google cloud functions :))

Vậy là mình đã nhầm lẫn giữa 2 thằng này. Đến đây mình đoán sẽ có một vài bạn giống mình khi lần đầu vọc vạch.
