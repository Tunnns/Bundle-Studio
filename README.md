[README.md](https://github.com/user-attachments/files/36255983/README.md)
# Bundle Studio

Công cụ Windows để trích xuất asset từ TFT Live, VALORANT Live, Liên Minh Huyền Thoại và một số gói Unity. Giao diện dùng logo của Mtuns Tool MC và các điều khiển Sakuga VFX.

## Tải và chạy

1. Tải tệp ZIP phát hành, giải nén **toàn bộ** vào một thư mục.
2. Mở `BundleStudio.exe`. Máy cần Microsoft Edge WebView2 Runtime.
3. Chọn game trong **Information**, sau đó chọn tệp hoặc thư mục nguồn và thư mục xuất.
4. Nhập Key của game nếu gói yêu cầu. Chọn thư mục xuất trước khi bấm **Lưu Key**, hoặc chạy trích xuất để lưu Key sau khi tác vụ thành công.
5. Bấm **Trích xuất asset**. Với TFT, có thể chọn Gwen/Yasuo và bấm **Xuất .blend**.

Giữ các thư mục `_internal`, `Engine`, `WebUI` và `LICENSES` cạnh EXE. Nút **Game Live** dùng các đường dẫn Riot mặc định trên máy tạo bản phát hành; nếu game nằm chỗ khác, dùng **Chọn tệp** hoặc **Thư mục**.

## Định dạng

| Game | Nguồn | Lưu ý |
| --- | --- | --- |
| TFT Live | Paks, `.pak`/`.utoc` | Xuất `.blend` cho Gwen Chibi Hồng Pha Lê và Yasuo Chibi bản gốc; cần Blender 5.0 trở lên. |
| VALORANT Live | `.pak` | Dùng Key VALORANT riêng. IoStore v5 (`.utoc`/`.ucas`) chưa được hỗ trợ. |
| Liên Minh Huyền Thoại | `.wad.client` | Xuất tên tệp theo hash; luồng WAD này không cần Key AES. |
| Unity | AssetBundle và tệp asset Unity tương thích | Nhập Key Unity China nếu gói yêu cầu. |

## Key và dữ liệu cá nhân

Mỗi game có Key riêng. Bundle Studio mã hóa Key bằng Windows DPAPI trong hồ sơ người dùng. Khi chọn thư mục xuất và lưu Key, app tạo tệp ẩn `.bundle-studio-keys.txt` trong thư mục đó; nội dung Key trong tệp cũng được mã hóa bằng DPAPI. Tệp này chỉ đọc lại được bằng cùng tài khoản Windows. ZIP phát hành không chứa Key, asset đã trích xuất hoặc dữ liệu game.

## Ghi công

Giao diện dùng [Sakuga VFX](https://github.com/finktheartist/sakuga-vfx) theo giấy phép MIT trong `LICENSES`. Logo và bố cục About dùng cùng bộ nhận diện với Mtuns Tool MC. Kênh của tác giả: [Thợ Kaitou](https://www.youtube.com/@kaitouaonhayy).
