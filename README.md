# Helm

Repository này chứa Helm charts và cấu hình GitOps cho các môi trường ShortLinks.

## Cấu trúc

- `charts/`: Helm chart của các API, UI và thành phần hạ tầng; cấu hình môi trường Dev nằm trong các file `values-dev.yaml` tương ứng.
- `argocd/`: AppProject, Application manifests, bootstrap và tài liệu/cấu hình liên quan đến Argo CD. Các Application Dev tham chiếu chart trong repository này.
- `.github/workflows/`: GitHub Actions cập nhật image tag Dev khi nhận sự kiện `repository_dispatch` từ repository dịch vụ. Hai workflow hiện có là `shortlink-api-image.yml` và `compareshop-api-image.yml`.

## Luồng cập nhật image Dev

Repository ShortLinkAPI và CompareShopAPI build, publish image rồi gửi `repository_dispatch` tới repository này. Workflow `shortlink-api-image.yml` cập nhật tag trong `charts/shortlink-api/values-dev.yaml`; `compareshop-api-image.yml` cập nhật tag trong `charts/compareshop-api/values-dev.yaml` (bao gồm worker). Các thay đổi tag được commit lên `main`. Argo CD theo dõi cấu hình ứng dụng Dev và tự đồng bộ các chart khi cấu hình thay đổi.

## Quy ước thay đổi

Mọi thay đổi hạ tầng và cấu hình trong repository này đi qua pull request để được xem xét. Không chỉnh sửa trực tiếp tài nguyên trên Kubernetes cluster.

## CompareShop database migrations

Hai chart `compareshop-api` và `compareshop-auth-api` có Kubernetes Job tùy chọn chạy image service với `--migrate-only`. Job dùng repository/tag đang cấu hình trong chart, nhận chuỗi kết nối từ Secret riêng và chỉ báo thành công khi lệnh migration thoát thành công. `migration.enabled` mặc định là `false`; đây là Job thông thường, không phải Helm hook và không tự chạy. Values dev không bật Job.

Trước khi migration production, cần phê duyệt target và maintenance window, sao lưu cả hai database và xác minh có thể restore, xác nhận tên/key của migration Secret trỏ đúng database, kiểm tra lịch sử migration đã áp dụng và object dở dang trùng tên. Không đưa chuỗi kết nối vào Helm values, đối số lệnh hoặc log. Secret contract mặc định là `compareshop-api-migration[connection-string]` và `compareshop-auth-api-migration[connection-string]`; có thể đổi bằng `migration.secretName` hoặc `migration.secretKey`.

Chạy Job AuthAPI trước, sau đó Job CompareShopAPI; dùng values override tạm chỉ bật `migration.enabled: true` cho một chart mỗi lần. Chờ Job báo `Complete`, rồi kiểm tra EF migration history và health của service. Sau khi chạy, đặt `migration.enabled: false` để gỡ Job. Muốn chạy lại, tắt Job và cập nhật release trước khi bật lại; Helm upgrade không chạy lại Job đã tồn tại.

Nếu migration lỗi, dừng rollout và kiểm tra log Job nhưng không để lộ thông tin kết nối. Helm rollback không hoàn tác thay đổi schema. Chỉ dùng forward-fix đã review hoặc migration rollback đã test khi an toàn với dữ liệu; nếu không, restore bản backup đã xác minh theo quy trình khôi phục database. Không bật các Job trong production values trước khi maintenance window và credential migration được phê duyệt rõ ràng.
