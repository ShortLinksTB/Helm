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

Hai chart `compareshop-api` và `compareshop-auth-api` có Kubernetes Job tùy chọn chạy image service với `--migrate-only`, đọc chuỗi kết nối từ Secret riêng. Ở chart `compareshop-api`, Job là Argo CD `PreSync` hook với tên ổn định và chính sách `BeforeHookCreation`. Khi được bật, Job chạy trước khi sync tài nguyên ứng dụng mới; nếu migration lỗi, sync dừng và rollout mới không diễn ra. Job của `compareshop-auth-api` vẫn là Job thường và nằm ngoài thay đổi này. Cả hai chart giữ `migration.enabled: false` mặc định; values dev và production của CompareShopAPI cũng để cờ này tường minh là `false` cho đến khi credential và kế hoạch rollout tương ứng sẵn sàng.

Trước khi migration production, cần phê duyệt target và maintenance window, sao lưu cả hai database và xác minh có thể restore, xác nhận tên/key của migration Secret trỏ đúng database, kiểm tra lịch sử migration đã áp dụng và object dở dang trùng tên. Không đưa chuỗi kết nối vào Helm values, đối số lệnh hoặc log. Secret contract mặc định là `compareshop-api-migration[connection-string]` và `compareshop-auth-api-migration[connection-string]`; có thể đổi bằng `migration.secretName` hoặc `migration.secretKey`.

Khi chạy migration thủ công, chạy Job AuthAPI trước, sau đó bật hook CompareShopAPI cho đúng môi trường. Chờ Job migration báo `Complete`, rồi kiểm tra EF migration history và health của service. Giữ `migration.enabled: false` ngoài rollout migration đã được phê duyệt. Argo CD tạo lại hook CompareShopAPI trước mỗi lần sync; khi bật hook, mọi lần sync đều phụ thuộc vào migration hoàn tất thành công.

Lần đầu chỉ bật hook có thể không tạo sync mới dù Argo đã nhận revision và hiển thị `Synced`; khi đó cần bấm Sync thủ công một lần. Các lần deploy sau, khi CI cập nhật `image.tag`, tạo thay đổi manifest và hook sẽ chạy theo lần sync đó.

Nếu migration lỗi, dừng rollout và kiểm tra log Job nhưng không để lộ thông tin kết nối. Helm rollback không hoàn tác thay đổi schema. Chỉ dùng forward-fix đã review hoặc migration rollback đã test khi an toàn với dữ liệu; nếu không, restore bản backup đã xác minh theo quy trình khôi phục database. Không bật các Job trong production values trước khi maintenance window và credential migration được phê duyệt rõ ràng.
