# Runbook sao lưu DEV homelab

Runbook này chỉ áp dụng cho `shortlink-infra-dev`. PR acceptance bật CronJob và monitoring nhưng đặt `spec.suspend: true`; vì vậy không có lịch tự chạy. Chỉ owner tạo Job thủ công trong cửa sổ đã chốt. Nguồn Kubernetes Secret và Pulumi vẫn tắt. Chưa coi là có backup cho tới khi có artifact thật, `RESTORE VERIFYONLY` đạt và khôi phục thành công vào môi trường cô lập.

## Trạng thái triển khai

- Image adapter đã được build/push bởi workflow Infra cho commit `80608722830c9d8ad4e6ac4c30a84ef6ba3aca01`; chart ghim theo digest OCI, không dùng tag trôi.
- SQL backup dùng login `homelab_backup`, Secret `homelab-backup-sql/password`, sáu DB DEV và certificate `HomelabBackupCert`. SQL Server ghi `.bak` đã mã hóa native vào mount chung; adapter thêm lớp age rồi tạo SHA-256.
- MinIO chỉ đọc bốn bucket được duyệt; Secret được tham chiếu qua key names, không chứa giá trị trong chart.
- Export Secret Kubernetes chỉ giữ 17 tên DEV trong chart này; namespace PRD được loại khỏi PR này. Nguồn và RBAC vẫn tắt. Khi bật, `get` cho phép đọc toàn bộ `data` của đúng Secret đó.
- Acceptance PR dựng Pushgateway, Prometheus rule >26 giờ và dashboard Grafana; chưa có metric runtime hay alert firing. Không có Alertmanager/receiver nên hiện không gửi thông báo đẩy.

## Owner preflight trước khi bật job

1. Xác nhận Argo đã sync commit Helm được owner merge và chỉ ứng dụng DEV `shortlink-infra-dev` thay đổi.
2. Trên host, chạy preflight chỉ đọc sau đây. `findmnt` phải xác nhận filesystem ext4, UUID `89b60003-e2e9-44f1-9015-0492051e73a7`, mount target `/mnt/backup`; `stat` phải cho `10001:10001 750`; `df` phải còn dung lượng đủ cho lần backup. `cat` marker phải in đúng UUID:

   ```sh
   findmnt -T /mnt/backup/homelab -o TARGET,SOURCE,FSTYPE,UUID,OPTIONS
   stat -c '%u:%g %a %n' /mnt/backup/homelab
   cat /mnt/backup/homelab/.homelab-backup-volume-uuid
   df -h /mnt/backup/homelab
   ```

   Nếu marker chưa có, sai nội dung, hoặc bất kỳ kết quả nào khác dự kiến thì DỪNG. Đường dẫn đúng là trong hostPath `/mnt/backup/homelab` (không phải `/mnt/backup`). Chỉ owner tạo/sửa marker sau khi xác minh mount UUID; agent không thao tác trên host.
3. Owner kiểm tra metadata Secret mà không xuất giá trị:

   ```sh
   kubectl -n shortlink-infra-dev get secret homelab-backup-sql -o go-template='{{.metadata.namespace}}/{{.metadata.name}} keys={{range $k, $_ := .data}}{{$k}} {{end}}{{"\n"}}'
   kubectl -n shortlink-infra-dev get secret homelab-backup-minio -o go-template='{{.metadata.namespace}}/{{.metadata.name}} keys={{range $k, $_ := .data}}{{$k}} {{end}}{{"\n"}}'
   ```

   Kết quả chỉ liệt kê tên/key: `homelab-backup-sql` có `password`; `homelab-backup-minio` có `access-key` và `secret-key`. Không dùng `-o yaml/json`, không gửi Secret cho agent. Nếu Secret hoặc key thiếu thì DỪNG.
4. Owner đã chọn tối nay (13-12-2026) và tự đảm nhiệm phần DBA; trước khi bắt đầu cần owner báo giờ cụ thể để các bước được giám sát. Backup đọc DB DEV đang hoạt động và tạo I/O trên SQL/MinIO; không chạy ngoài cửa sổ owner đã chốt.
5. Sau khi owner merge PR acceptance, xác nhận Argo `shortlink-infra-dev` `Synced/Healthy`, CronJob và Pushgateway tồn tại, CronJob `suspend: true`, chưa có Job/Pod backup. `sources.kubernetes.enabled: false` và `sources.pulumi.enabled: false` phải giữ nguyên. Lệnh:

   ```sh
   kubectl -n argocd get application shortlink-infra-dev -o jsonpath='{.status.sync.status}{" "}{.status.health.status}{"\n"}'
   kubectl -n shortlink-infra-dev get cronjob homelab-backup -o jsonpath='suspend={.spec.suspend} schedule={.spec.schedule}{"\n"}'
   kubectl -n shortlink-infra-dev get statefulset pushgateway
   kubectl -n shortlink-infra-dev get jobs,pods -l app.kubernetes.io/name=homelab-backup
   ```

   Kết quả mong đợi: `Synced Healthy`, `suspend=true`, Pushgateway `1/1`, không có Job/Pod backup. Nếu khác bất kỳ điểm nào thì DỪNG.

## Chạy thử backup có kiểm soát

Sau khi PR bật workload được review và owner merge:

1. Xác nhận CronJob và Pushgateway đã xuất hiện ở namespace `shortlink-infra-dev`, Argo `Synced/Healthy`, CronJob `SUSPEND=true`, và chưa có Job/Pod backup. Lệnh:

   ```sh
   kubectl -n shortlink-infra-dev get cronjob homelab-backup -o jsonpath='suspend={.spec.suspend} schedule={.spec.schedule}{"\n"}'
   kubectl -n shortlink-infra-dev get statefulset pushgateway
   kubectl -n shortlink-infra-dev get jobs,pods -l app.kubernetes.io/name=homelab-backup
   ```

   Kết quả mong đợi: `suspend=true`, Pushgateway `1/1`, không có Job/Pod backup. Nếu CronJob không suspended, thiếu Pushgateway, preflight host/Secret không đạt, hoặc có Job/Pod bất ngờ thì DỪNG; không chạy lệnh tạo Job.
2. Sau khi owner báo giờ bắt đầu và hoàn tất preflight, tạo duy nhất một Job thủ công. Lệnh có thể sao chép:

   ```sh
   job="homelab-backup-acceptance-$(date +%Y%m%d%H%M)"
   kubectl -n shortlink-infra-dev create job --from=cronjob/homelab-backup "$job"
   kubectl -n shortlink-infra-dev get job "$job" -w
   kubectl -n shortlink-infra-dev logs -f "job/$job"
   ```

   Kết quả mong đợi: Job hoàn tất; log không chứa env, credential, Secret value hoặc dữ liệu SQL/object. Nếu Job lỗi, owner dừng theo dõi, lưu thông báo đã redacted, rồi xóa đúng Job: `kubectl -n shortlink-infra-dev delete job "$job" --cascade=foreground`. Không tự tạo lại trước khi tìm nguyên nhân. Muốn hoàn tác cấu hình, đổi cả `homelabBackup.enabled` và `backupMonitoring.enabled` về `false` qua PR DEV do owner merge; không sửa cluster trực tiếp.
3. Trên host, xác nhận chỉ có artifact `.age` cuối cùng cùng file `.sha256`; không còn `.partial` hay `.bak` tạm. Kiểm tra SHA-256 bằng `sha256sum -c <artifact>.sha256`, ghi timestamp/kích thước/hash (hash ciphertext) vào issue. Nếu marker, mount UUID, dung lượng trống hoặc quyền sai thì không chạy và không ghi/xóa file.
4. Trên Grafana/Prometheus DEV, xác nhận `homelab_backup_last_run_success == 1`, `homelab_backup_last_success_timestamp_seconds` mới, duration/bytes; xác nhận rule `HomelabBackupStale`, `HomelabBackupMetricsMissing`, `HomelabBackupLastRunFailed` được nạp. Có thể dùng Prometheus UI/Explore với các biểu thức dưới đây; trước khi Job chạy, metric thành công chưa tồn tại là bình thường, nhưng sau Job phải có giá trị mới:

   ```promql
   homelab_backup_last_run_success{job="homelab-backup"}
   homelab_backup_last_success_timestamp_seconds{job="homelab-backup"}
   homelab_backup_last_run_duration_seconds{job="homelab-backup"}
   homelab_backup_last_run_bytes{job="homelab-backup"}
   ```

   Mô phỏng alert chỉ trong môi trường DEV theo cách không ghi/xóa dữ liệu; không tuyên bố alert chạy thật cho đến khi rule/panel được nhìn thấy. Receiver đẩy chưa được cấu hình.

Nếu job lỗi, dừng tại đây; giữ nguyên artifact tốt trước đó, lưu thông báo lỗi đã redacted và không bật thêm source.

## Khôi phục SQL cô lập (owner + DBA)

Thực hiện trên SQL Server/instance thử riêng, không dùng DB hay PVC đang phục vụ ứng dụng. RTO tính từ lúc bắt đầu giải mã đến khi xác nhận dữ liệu đọc được:

1. Owner giải mã artifact age trên máy tin cậy vào thư mục staging được bảo vệ. Trước đó DBA cài certificate backup và private key đã lưu ngoại tuyến vào instance SQL cô lập. Ví dụ lệnh giải mã (đường dẫn staging phải được bảo vệ và có đủ dung lượng):

   ```sh
   cd /mnt/backup/homelab && sha256sum -c <artifact>.age.sha256
   age --decrypt --identity /secure/offline/homelab-backup-age.key --output /secure/staging/<database>.bak /mnt/backup/homelab/<database>.bak.age
   ```

   Không chép khóa vào host/cluster/repo/chat. Khi import certificate, dùng đúng `.cer`/`.pvk` và mật khẩu đã lưu offline; nhập mật khẩu trong phiên quản trị an toàn, không đặt password thật trong command line, script, shell history, log hay issue. Ví dụ T-SQL chỉ chạy trên instance cô lập (thay placeholder ngay trong phiên an toàn):

   ```sql
   USE [master];
   CREATE CERTIFICATE [HomelabBackupCert]
     FROM FILE = N'<secure-path/HomelabBackupCert.cer>'
     WITH PRIVATE KEY (
       FILE = N'<secure-path/HomelabBackupCert.pvk>',
       DECRYPTION BY PASSWORD = N'<nhập mật khẩu export trong phiên an toàn>'
     );
   ```

2. DBA kiểm tra ciphertext SHA-256 trước giải mã. Sau giải mã, chạy lệnh sau trên instance cô lập; kết quả mong đợi là `The backup set is valid`:

   ```sql
   RESTORE VERIFYONLY FROM DISK = N'<path-to-decrypted-bak>' WITH CHECKSUM;
   ```

   Ghi PASS/FAIL đã redacted. Nếu `VERIFYONLY` fail hoặc certificate không mở được, DỪNG; không tiếp tục restore.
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

5. DBA/owner kiểm tra các bảng và số dòng đã thống nhất, ghi thời điểm bắt đầu, thời điểm dữ liệu đọc được, tổng thời gian (RTO), dung lượng và kết quả. Không đưa dữ liệu nhạy cảm vào issue.
6. Dọn DB thử chỉ sau khi owner/DBA xác nhận kết quả và target đúng; giữ artifact backup.

## Khôi phục MinIO cô lập

Owner giải mã archive trên máy tin cậy và kiểm tra manifest. Adapter lưu object payload dưới `objects/<sha256(object-key)>`; `BACKUP-MANIFEST.txt` ánh xạ đường dẫn đó về object key gốc. Không giải nén trên cluster/host backup, không dump manifest hoặc object key vào issue. Ví dụ:

```sh
sha256sum -c /mnt/backup/homelab/<minio-artifact>.tar.gz.age.sha256
install -d -m 0700 /secure/staging/minio-restore
age --decrypt --identity /secure/offline/homelab-backup-age.key \
  --output /secure/staging/minio-restore/archive.tar.gz \
  /mnt/backup/homelab/<minio-artifact>.tar.gz.age
tar -tzf /secure/staging/minio-restore/archive.tar.gz
tar -xzf /secure/staging/minio-restore/archive.tar.gz -C /secure/staging/minio-restore
```

DBA/operator dùng manifest để upload từng `objects/<sha256>` vào bucket cô lập mới theo `object_key`; tuyệt đối không dùng bucket nguồn, `mc mirror --remove`, hoặc thông tin đăng nhập user read-only `homelab-backup`. Cần credential ghi chỉ cho bucket thử, cung cấp qua profile/secret store an toàn và không đưa vào đối số/lịch sử shell. Xác minh số object và tổng byte so với manifest, ghi kết quả/RTO đã redacted. Nếu chưa có credential ghi giới hạn bucket thử hoặc chưa thể đối chiếu manifest, dừng và xin owner chuẩn bị; không mở quyền ghi cho backup user.

## Tiêu chí để nghiệm thu GOOD-126

- Job hoàn tất cho sáu DB và bốn bucket DEV; artifacts đã age-encrypt, có SHA-256 và retention chạy đúng.
- `RESTORE VERIFYONLY ... WITH CHECKSUM` đạt và restore SQL vào instance/DB cô lập thành công, `DBCC CHECKDB` đạt, đối chiếu dữ liệu được owner/DBA xác nhận.
- Khôi phục MinIO vào bucket thử thành công; metric/rule/panel được kiểm chứng trên DEV; ghi RTO thực tế và giới hạn receiver chưa có.
- Mọi bước chạy trên dữ liệu sống phải được owner/DBA khởi động và giám sát. Agent không đọc Secret, chạy SQL/DDL, thao tác PVC, hay thay đổi PRD.
