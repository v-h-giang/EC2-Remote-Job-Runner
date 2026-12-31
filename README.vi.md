# EC2 Remote Job Runner v0.3.6

[English](README.md) · **Tiếng Việt**

Chạy ứng dụng đã build sẵn trên EC2 Windows hoặc Linux. Kết quả được lưu lên S3 và EC2 tự động bị xóa sau khi chạy xong. Không cần trình biên dịch, Docker, SSH hay giữ terminal local luôn mở.

## Mục lục

- [Điều kiện cần thiết](#section-prerequisites)
- [Cài đặt bản đã đóng gói](#section-installation)
- [Setup AWS](#section-aws-setup)
- [Chuẩn bị job](#section-prepare-job)
- [Chạy và lấy kết quả](#section-run-and-download)
- [Chi phí và an toàn](#section-costs-and-safety)
- [Giấy phép](#section-license)

---

<a name="section-prerequisites"></a>

## Điều kiện cần thiết

- Đã cài AWS CLI v2.
- Có tài khoản AWS với quyền IAM cần thiết.
- Có AWS CLI profile đã cấu hình và xác thực.

<a name="section-installation"></a>

## Cài đặt bản đã đóng gói

Trên Windows, giải nén ZIP và chạy lệnh cài đặt local tại thư mục vừa giải nén:

```powershell
.\ec2-run.exe --install
```

Trên Linux, giải nén TAR.GZ và chạy executable (quyền thực thi được giữ nguyên):

```bash
tar -xzf EC2-Remote-Job-Runner-v0.3.6-linux-x64.tar.gz
./ec2-run --install
```

Có thể dùng `install` thay cho `--install`. Lệnh sao chép executable vào thư mục command của người dùng, đăng ký PATH không cần quyền Administrator/root và giữ nguyên cấu hình AWS. Mở lại terminal. Trên Linux, dùng APT để nâng cấp bản cài từ DEB. Vẫn có thể thêm thư mục giải nén vào PATH thủ công.
Trên Linux tương thích Debian, gói `.deb` cài `ec2-run` vào `PATH`.
Bản đã đóng gói không yêu cầu cài Python trên máy cá nhân.

```text
ec2-run --version
```

Nếu cài từ mã nguồn riêng, xem [BUILD.md](BUILD.md). Cách cài này cần Python 3.11 trở lên.

### Trợ giúp dòng lệnh

```text
ec2-run --help
ec2-run install --help
ec2-run help
ec2-run setup --help
ec2-run submit --help
ec2-run guide
```

<a name="section-aws-setup"></a>

## Setup AWS

Thay `my-aws-profile` bằng tên profile thực tế.

```text
ec2-run setup --profile my-aws-profile --region ap-northeast-1
```

> [!NOTE]
> Setup tạo tài nguyên AWS dùng chung, không khởi động EC2. Có thể phát sinh phí nhỏ từ Lambda chạy thử, API và lưu trữ. Không có watchdog định kỳ khi không chạy job.

Nếu đã setup v0.2.x hoặc v0.3.x, chỉ cần cài lại CLI, không cần setup lại AWS. Nếu nâng cấp từ v0.1.0, chạy lại setup với đúng profile, region và stack cũ sau khi tất cả job và cleanup hoàn tất.

<a name="section-prepare-job"></a>

## Chuẩn bị job

Để chạy trên EC2 Windows:

```text
ec2-run init --os windows
```

Tạo thư mục app.

Để chạy trên EC2 Linux, dùng `ec2-run init --os linux` thay thế.

Bỏ file thực thi (`main.exe` trên Windows, `main` trên Linux), thư viện cần thiết và dữ liệu input vào thư mục app. Đường dẫn app tính từ `job.toml`. File thực thi phải tương thích với hệ điều hành và kiến trúc CPU đã chọn.

> [!NOTE]
> Nếu không khai báo, `job.source` mặc định là `./app` và `aws.market` mặc định là `spot`. Nếu muốn gửi cả thư mục chứa TOML, hãy đặt source rõ ràng.

Mở `job.toml` và kiểm tra:

| Tham số | Ý nghĩa |
| --- | --- |
| `job.name` | mặc định `my-job`; đổi tên để phân biệt các job. |
| `job.source` | thư mục gửi lên EC2 (mặc định `./app`). |
| `execution.command` | sửa nếu tên file thực thi khác mặc định. |
| `hardware` | chọn CPU, RAM và dung lượng ổ đĩa. |
| `aws.market` | mẫu mặc định là `spot`; nếu bỏ dòng này vẫn dùng `spot`. Đặt `on-demand` nếu cần. |
| `output.include` | chỉ định các file cần lấy về. |
| `budget.max_compute_usd` | giới hạn chi phí compute ước tính. |
| `checkpoint.enabled` | bật sao lưu output định kỳ nếu cần. |

### Ví dụ chọn file output

```toml
[output]
include = ["result_*", "*.log"]
exclude = ["*.exe", "*.dll"]
changed_only = false
delete_after_download = true
```

Sửa phần output có sẵn, không thêm một phần output thứ hai. Các pattern trên lấy file ở thư mục gốc app; dùng `**/result_*` nếu muốn tìm cả thư mục con. Checkpoint dùng chung bộ lọc output. Thông số OpenMP mặc định đã được comment.

<a name="section-run-and-download"></a>

## Chạy và lấy kết quả

```text
ec2-run plan job.toml
ec2-run submit job.toml
```

> [!IMPORTANT]
> Plan kiểm tra cấu hình và ước tính chi phí, không tạo EC2. Submit phát sinh chi phí AWS. Chờ thông báo `SUBMITTED` rồi mới tắt terminal hoặc máy tính.

Dùng đúng tên job trong `job.toml`:

```text
ec2-run list
ec2-run history my-job
ec2-run status my-job
ec2-run get-result my-job
ec2-run get-checkpoint my-job
ec2-run logs my-job
ec2-run cleanup
```

Get-result lấy kết quả cuối mới nhất còn lưu theo tên job. Nếu job thất bại hoặc hết giờ, kết quả có thể chưa hoàn chỉnh và app sẽ cảnh báo. Không bắt buộc dùng run ID. Kết quả được lưu tại `results/NAME/RUN_ID/result/output/`.

> [!IMPORTANT]
> Dừng job bằng `ec2-run cancel my-job`. Lệnh này xóa EC2 ngay và có thể mất output chưa lưu. Cleanup chỉ kiểm tra tài nguyên, không xóa hàng loạt.

Nếu không có file nào khớp bộ lọc output khi kết thúc, hãy kiểm tra log. Bạn vẫn có thể lấy lại checkpoint đã lưu của lần chạy đó.

> [!NOTE]
> Mặc định, file kết quả cuối trên S3 tự xóa sau khi tải về, kiểm tra SHA-256 và giải nén thành công. Đặt `output.delete_after_download = false` trước khi submit hoặc thêm `--keep-s3` vào `get-result` để giữ file. Checkpoint và metadata nhỏ vẫn còn.

Muốn xóa dữ liệu của lần chạy mới nhất:

```text
ec2-run delete-result my-job --yes
```

Chỉ cần `--run-id` khi muốn chọn lần chạy khác. Ứng dụng chỉ cho xóa sau khi xác nhận đã dọn xong EC2, ổ đĩa EBS, file đầu vào và watchdog.

<a name="section-costs-and-safety"></a>

## Chi phí và an toàn

- Mẫu TOML: Spot, tối thiểu 2 vCPU và 8 GiB RAM, disk 40 GiB, app chạy tối đa 6 giờ, giới hạn compute ước tính 2 USD. Giá và tài nguyên thực tế có thể khác; luôn chạy plan trước.
- **Budget không phải giới hạn hóa đơn tuyệt đối.** Bootstrap, thu hồi tài nguyên, EBS, IP, S3, API, log và truyền dữ liệu có thể phát sinh thêm phí.
- Spot có thể bị thu hồi. Checkpoint lưu các file đã chọn, không lưu bộ nhớ của app đang chạy; chưa hỗ trợ tự resume.
- Watchdog thu hồi tài nguyên từng job khi kết thúc hoặc quá deadline. S3 giữ kết quả đến khi tải về hoặc chủ động xóa; tài nguyên setup dùng chung vẫn tồn tại; kiểm tra cleanup khi cần.
- Chỉ chạy ứng dụng đáng tin cậy. IAM Role dùng chung của EC2 có thể truy cập vùng dữ liệu của các job khác trong cùng bucket. Không đặt thông tin xác thực trong source hoặc `job.toml`.
- Đã kiểm thử offline, chưa xác minh chạy EC2 thật và Windows. Nên chạy thử ngắn trước.

[Giá AWS EC2](https://aws.amazon.com/ec2/pricing/on-demand/) - [Giá S3](https://aws.amazon.com/s3/pricing/)

<a name="section-license"></a>

## Giấy phép

Proprietary Freeware, miễn phí sử dụng cá nhân và thương mại. Xem [LICENSE](LICENSE).
