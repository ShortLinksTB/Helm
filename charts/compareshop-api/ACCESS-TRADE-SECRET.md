# AccessTrade credential in dev

The `compareshop-api` Deployment reads `AffiliateNetworks__Credentials__accesstrade`
from key `affiliate-accesstrade-access-key` in the `compareshop-api-runtime` Secret
in namespace `compareshop-dev`. The credential value belongs in the `dev` GitHub
Environment secret `ACCESSTRADE_ACCESS_KEY` in `ShortLinksTB/Infra`; never put it in
Helm values or source control.

Before the first sync, create that GitHub Environment secret, merge the Helm change
so Argo CD installs the scoped Role and RoleBinding, then merge the Infra workflow
change to dev. On rotation, update the secret in that environment and run the
`Sync CompareShop AccessTrade credential (dev)` workflow in `ShortLinksTB/Infra`.
The workflow patches only the named Secret key, restarts the `compareshop-api`
Deployment so its environment is reloaded, and waits for the rollout. The value is
masked by GitHub Actions and is never printed by the workflow.
