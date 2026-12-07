# Cập nhật IP bằng HTML và GitHub API

Bản này chạy trực tiếp trên GitHub Pages. Trang quản lý `ip.html` dùng JavaScript gọi GitHub REST API để cập nhật file `ip` trong repo `volamtuan/volamtuan.github.io`. Người dùng không cần cài PHP, Node.js hoặc dịch vụ lưu trữ khác.

**IP được công khai:** sau khi xuất bản, mọi người mở URL `/ip` bằng trình duyệt hoặc gửi GET đều đọc được cùng một giá trị. File tĩnh trên GitHub Pages không phân biệt request từ ứng dụng với thao tác mở trang và không có khóa bảo vệ API đọc.

## Hai đường dẫn khác nhau

Các URL sử dụng sau khi GitHub Pages triển khai thành công:

| URL | Chức năng |
| --- | --- |
| `https://volamtuan.github.io/ip.html` | Trang quản lý để nhập IP, port và token GitHub |
| `https://volamtuan.github.io/ip` | Nội dung công khai, ban đầu là `171.247.30.185:4444` |

URL `github.com/.../blob/.../ip.html` là trang xem mã nguồn. Hãy dùng URL `github.io/ip.html` để chạy giao diện.

Giá trị ban đầu theo cấu hình của bạn là `171.247.30.185:4444`; các lần cập nhật tiếp theo thay đổi nội dung file `ip`. File này trước đây là shell script; nội dung cũ được giữ nguyên chính xác tại `scripts/ip-network-legacy.sh`. Không chạy bản sao này để cấu hình trang quản lý.

Tùy MIME type do GitHub Pages trả về, trình duyệt có thể tải file `/ip` xuống thay vì hiển thị trực tiếp; `fetch` và các request GET vẫn đọc được nội dung IP công khai.

## 1. Mở trang quản lý

Mở `https://volamtuan.github.io/ip.html`. Website lấy mã và dữ liệu từ nhánh `main`; workflow Pages nằm trong `.github/workflows/static.yml`. Có thể kiểm tra lần triển khai mới nhất ở tab **Actions** của repo. Ghi thay đổi vào một nhánh khác không tự cập nhật website đang dùng `main`.

Nếu file `ip` trên nhánh đã chọn còn chứa script hoặc nội dung không hợp lệ, giao diện sẽ từ chối ghi đè. Hãy kiểm tra đúng nhánh và bản triển khai.

## 2. Tự tạo token GitHub

Trên GitHub, vào **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**:

1. Đặt tên dễ nhớ, chẳng hạn `IP Manager`, và chọn ngày hết hạn phù hợp.
2. **Resource owner:** `volamtuan`.
3. **Repository access:** chọn **Only select repositories**, rồi chọn `volamtuan.github.io`.
4. Trong quyền repository, đặt **Contents: Read and write**.
5. Tạo token và nhập trực tiếp vào ô token trên trang quản lý. Không gửi token trong chat hoặc lưu token vào mã nguồn.

Không cần cấp quyền Workflows vì giao diện chỉ cập nhật file dữ liệu `ip`, không chỉnh file workflow. Token không phải mật khẩu tài khoản GitHub. Nó được gửi tới `api.github.com` trong header xác thực, không đưa vào URL. Giao diện giữ token trong phiên đang mở, không lưu token vào bộ nhớ trình duyệt; rời trang hoặc dùng nút xóa sẽ xóa token trong giao diện.

## 3. Đổi IP

1. Giữ repo `volamtuan/volamtuan.github.io` và nhánh `main`, nhập token, rồi tải nội dung hiện tại.
2. Nhập IPv4 và port. Mỗi phần IPv4 phải trong khoảng 0–255; port là số nguyên từ 1 đến 65535.
3. Bấm cập nhật. Giao diện ghi một commit mới vào GitHub qua Contents API.
4. Đợi workflow Pages triển khai commit đó, rồi bấm nút kiểm tra dữ liệu đã xuất bản.

**“Đã lưu vào GitHub” chưa có nghĩa URL công khai đã đổi ngay.** Pages cần chạy workflow và có thể còn độ trễ cache. Nếu giá trị công khai vẫn cũ, kiểm tra workflow và thử lại; không cần lưu liên tục để ép cập nhật.

Nếu dùng nút lấy IP Internet của thiết bị, kết quả là IP của mạng đang mở trang. Khi quản lý VPS từ iPhone, hãy nhập IP VPS nếu đó mới là địa chỉ cần công khai.

## Đọc từ ứng dụng

Sau khi lưu và xuất bản thành công:

```bash
curl -fsSL 'https://volamtuan.github.io/ip'
```

```javascript
const response = await fetch('https://volamtuan.github.io/ip', {
  method: 'GET',
  cache: 'no-store'
});
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const endpoint = (await response.text()).trim();
console.log(endpoint); // Ví dụ: 203.0.113.10:4444
```

`203.0.113.10` là địa chỉ minh họa. API đọc không cần token. Phần cập nhật phải dùng **PUT tới GitHub API**; GET chỉ lấy dữ liệu, không ghi file.

## Khi gặp lỗi

| Hiện tượng | Cách xử lý |
| --- | --- |
| Token không được chấp nhận hoặc thiếu quyền | Kiểm tra hạn token, repo đã chọn và quyền Contents Read and write |
| HTTP 409 khi lưu | File đã thay đổi; tải lại nội dung để lấy SHA mới rồi kiểm tra trước khi lưu tiếp |
| HTTP 422 khi lưu | Tải lại nội dung, kiểm tra dữ liệu, thông báo GitHub và quy tắc nhánh; không tự lặp ghi liên tục |
| GitHub đã lưu nhưng `/ip` chưa đổi | Kiểm tra Actions/Pages và dùng nút kiểm tra dữ liệu đã xuất bản |
| Giao diện báo file chứa nội dung không hợp lệ | Kiểm tra đúng nhánh và file `ip` chứa dữ liệu IP; không dùng giao diện để ghi đè file khác |

Nếu `main` có quy tắc bắt buộc pull request hoặc giới hạn ghi, token vẫn phải tuân theo quy tắc đó. Giao diện sẽ hiện lỗi từ GitHub khi không thể ghi trực tiếp.

## Tài liệu chính thức

- [GitHub REST Contents API: đọc, ghi file và SHA](https://docs.github.com/en/rest/repos/contents).
- [Tạo fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).
- [Xuất bản GitHub Pages bằng workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
