## Try to crack
# 1. ĐỀ BÀI
![alt text](image.png)
Ta dự đoán được đây là một thử thách liên quan đến Steg tools.

# 2. Ý TƯỞNG
Vì vậy, tôi sẽ tiến hành sử dụng những mẫu khai thác cơ bản trong steg challenge như sử dụng những câu lệnh `steghide extract -sf output.jpg`, `zsteg`, ... để khai thác thông tin và truy tìm flag.

# 3. CÁCH LÀM
Sau khi tải tệp của đề bài, đây là một tệp hình ảnh:
![alt text](image-1.png)

Vì vậy, tôi đã tìm hiểu thử xem coi có gói tin nào được giấu trong thông tin của bức ảnh không thì bị yêu cầu passphrase:
![alt text](image-2.png)

Do đó, tôi đã thử phá mật mã (passphrase) bằng cách sử dụng bộ từ điển mật khẩu rockyou.txt. (https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt). 

Tiếp theo, tôi đã sử dụng công cụ `stegseek` để thực hiện tấn công brute-force (thử sai liên tục) mật mã dựa trên bộ từ điển đối với file ảnh: `stegseek chall.jpg rockyou.txt` thì biết passphrase chính là `123456` 
![alt text](image-4.png)

Khi nhập passphrase này, tôi nhận được một tệp `somethingforyou.zip` mà khi `unzip` thì nhận được một file.txt và một tệp hình. Khi tôi đọc file.txt thì nhận được nửa flag đầu. 
![alt text](image-6.png)

Tệp còn lại là một hình ảnh như sau:
![alt text](image-3.png)

Tôi tiếp tục sử dụng "công cụ" tiếp theo là `zsteg` để tìm kiếm thông tin được ẩn giấu trong hình ảnh thì thấy được nửa flag sau:
![alt text](image-5.png)
Từ đó, ta có flag hoàn chỉnh W1{n1c3_try_0n_th1s_st3g_chall3ng3}