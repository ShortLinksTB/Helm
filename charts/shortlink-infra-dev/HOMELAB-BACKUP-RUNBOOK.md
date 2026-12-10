# Runbook sao lưu DEV homelab

Runbook này chỉ áp dụng cho `shortlink-infra-dev`. CronJob và monitoring mặc định tắt. Chưa coi là có backup cho tới khi có artifact thật, `RESTORE VERIFYONLY` đạt và khôi phục thành công vào môi trường cô lập.

## Trạng thái triển khai

- Image adapter đã được build/push bởi workflow Infra cho commit `80608722830c9d8ad4e6ac4c30a84ef6ba3aca01`; chart ghim theo digest OCI, không dùng tag trôi.
- SQL backup dùng login `homelab_backup`, Secret `homelab-backup-sql/password`, sáu DB DEV và certificate `HomelabBackupCert`. SQL Server ghi `.bak` đã mã hóa native vào mount chung; adapter thêm lớp age rồi tạo SHA-256.
- MinIO chỉ đọc bốn bucket được duyệt; Secret được tham chiếu qua key names, không chứa giá trị trong chart.
- Export Secret Kubernetes chỉ giữ 17 tên DEV trong chart này; namespace PRD được loại khỏi PR này. Nguồn và RBAC vẫn tắt. Khi bật, `get` cho phép đọc toàn bộ `data` của đúng Secret đó.
- Pushgateway, Prometheus rule >26 giờ và dashboard Grafana có cấu hình opt-in; chưa có bằng chứng runtime. Không có Alertmanager/receiver nên hiện không gửi thông báo đẩy.

## Owner preflight trước khi bật job

1. Xác nhận Argo đã sync commit Helm được owner merge và chỉ ứng dụng DEV `shortlink-infra-dev` thay đổi.
2. Trên host, xác nhận `/mnt/backup/homelab` vẫn thuộc `10001:10001`, mode `0750`, filesystem ext4 có UUID `89b60003-e2e9-44f1-9015-0492051e73a7` và node là `thaibao-homelab`.
3. Tạo marker do adapter dùng để fail-closed khi hostPath tồn tại nhưng HDD chưa mount:

   ```sh
   printf '%s\n' '89b60003-e2e9-44f1-9015-0492051e73a7' | sudo tee /mnt/backup/homelab/.homelab-backup-volume-uuid >/dev/null
   sudo chown 10001:10001 /mnt/backup/homelab/.homelab-backup-volume-uuid
   sudo chmod 0640 /mnt/backup/homelab/.homelab-backup-volume-uuid
   ```

   Sau đó xác nhận `findmnt -T /mnt/backup/homelab` và `cat /mnt/backup/homelab/.homelab-backup-volume-uuid` trả đúng mount/UUID. Không chạy job nếu marker, UUID, filesystem hoặc owner/mode khác.
4. Xác nhận Secret hiện hữu chỉ theo metadata tên/key (không in hoặc đọc value): `homelab-backup-sql` có key `password`; `homelab-backup-minio` có `access-key` và `secret-key`. Không yêu cầu gửi Secret cho agent.
5. Owner/DBA duyệt thời gian chạy đầu tiên; backup đọc DB DEV đang hoạt động và tạo I/O trên SQL/MinIO. Đảm bảo còn dung lượng đủ và HDD đã được mount trước lúc chạy.
6. Owner duyệt riêng việc bật `homelabBackup.enabled` và `backupMonitoring.enabled` bằng PR vào chart DEV. Không bật nguồn Kubernetes trong cùng bước; vẫn giữ `sources.kubernetes.enabled: false` cho tới khi bước nghiệm thu cuối được duyệt.

## Chạy thử backup có kiểm soát

Sau khi PR bật workload được review và owner merge:

1. Xác nhận CronJob và Pushgateway đã xuất hiện ở namespace `shortlink-infra-dev`, Argo `Synced/Healthy`, và không có job đang chạy.
2. Owner tạo một Job thủ công từ CronJob với tên duy nhất, ví dụ `homelab-backup-acceptance-YYYYMMDDHHMM`; không chạy hai job đồng thời. Theo dõi trạng thái và log của Job; log adapter chỉ được chứa số lượng/tổng byte và lỗi đã lọc, không in env hoặc Secret.
3. Trên host, xác nhận chỉ có artifact `.age` cuối cùng cùng file `.sha256`; không còn `.partial` hay `.bak` tạm. Kiểm tra SHA-256 bằng `sha256sum -c <artifact>.sha256`, ghi timestamp/kích thước/hash (hash ciphertext) vào issue.
4. Trên Grafana/Prometheus DEV, xác nhận `homelab_backup_last_run_success == 1`, timestamp thành công mới, duration/bytes; xác nhận rule `HomelabBackupStale`, `HomelabBackupMetricsMissing`, `HomelabBackupLastRunFailed` được nạp. Mô phỏng alert chỉ trong môi trường DEV theo cách không ghi/xóa dữ liệu; không tuyên bố alert chạy thật cho đến khi rule/panel được nhìn thấy. Receiver đẩy chưa được cấu hình.

Nếu job lỗi, dừng tại đây; giữ nguyên artifact tốt trước đó, lưu thông báo lỗi đã redacted và không bật thêm source.

## Khôi phục SQL cô lập (owner + DBA)

Thực hiện trên SQL Server/instance thử riêng, không dùng DB hay PVC đang phục vụ ứng dụng:

1. Owner giải mã artifact age trên máy tin cậy vào thư mục staging được bảo vệ. Trước đó operator phải cài certificate backup và private key đã lưu ngoại tuyến vào instance thử, với mật khẩu chỉ nhập qua prompt an toàn. Không đặt khóa/mật khẩu trong command line, log hoặc issue.
2. DBA kiểm tra ciphertext SHA-256 trước giải mã. Sau giải mã, chạy `RESTORE VERIFYONLY FROM DISK = N'<path-to-decrypted-bak>' WITH CHECKSUM;`. Ghi kết quả PASS/FAIL đã redacted.
3. Chạy `RESTORE FILELISTONLY FROM DISK = N'<path-to-decrypted-bak>';` để lấy logical file names. Xác nhận tên DB thử chưa tồn tại.
4. Restore với tên DB thử duy nhất và file đích riêng trên instance cô lập:

   ```sql
   RESTORE DATABASE [GOOD126_RestoreTest_<timestamp>]
   FROM DISK = N'<path-to-decrypted-bak>'
   WITH MOVE N'<logical-data-name>' TO N'<isolated-data-path>',
        MOVE N'<logical-log-name>' TO N'<isolated-log-path>',
        CHECKSUM, RECOVERY, STATS = 10;
   DBCC CHECKDB ([GOOD126_RestoreTest_<timestamp>]) WITH NO_INFOMSGS;
   ```

5. DBA/owner kiểm tra các bảng và số dòng đã thống nhất, ghi tổng thời gian từ bắt đầu giải mã/verify đến dữ liệu đọc được (RTO), dung lượng và kết quả. Không đưa dữ liệu nhạy cảm vào issue.
6. Dọn DB thử chỉ sau khi owner/DBA xác nhận kết quả và target đúng; giữ artifact backup.

## Khôi phục MinIO cô lập

Owner giải mã một artifact MinIO trên máy tin cậy, kiểm tra manifest/số object/tổng byte, rồi DBA/operator phục hồi vào bucket thử mới. Không dùng mirror có xóa, không ghi vào bucket nguồn. Ghi kết quả và thời gian; không log object key/value nhạy cảm.

## Tiêu chí để nghiệm thu GOOD-126

- Job hoàn tất cho sáu DB và bốn bucket DEV; artifacts đã age-encrypt, có SHA-256 và retention chạy đúng.
- `RESTORE VERIFYONLY ... WITH CHECKSUM` đạt và restore SQL vào instance/DB cô lập thành công, `DBCC CHECKDB` đạt, đối chiếu dữ liệu được owner/DBA xác nhận.
- Khôi phục MinIO vào bucket thử thành công; metric/rule/panel được kiểm chứng trên DEV; ghi RTO thực tế và giới hạn receiver chưa có.
- Mọi bước chạy trên dữ liệu sống phải được owner/DBA khởi động và giám sát. Agent không đọc Secret, chạy SQL/DDL, thao tác PVC, hay thay đổi PRD.
