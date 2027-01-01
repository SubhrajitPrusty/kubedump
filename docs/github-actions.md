# GitHub Actions — daily manifest refresh

Run `kubedump refresh` on a schedule and open a PR whenever manifests change.

```yaml
name: kubedump refresh

on:
  schedule:
    - cron: "0 2 * * *"
  workflow_dispatch:

permissions:
  id-token: write
  contents: write
  pull-requests: write

jobs:
  refresh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Install Go
        uses: actions/setup-go@v5
        with:
          go-version: "1.22"
          cache: false

      - name: Build kubedump
        run: |
          git clone https://github.com/SubhrajitPrusty/kubedump /tmp/kubedump
          cd /tmp/kubedump && go build -o /usr/local/bin/kubedump .

      - uses: azure/setup-kubectl@v4
      - uses: azure/setup-helm@v4

      - name: Install kubectl-neat
        run: |
          NEAT_VERSION=$(curl -sSf https://api.github.com/repos/itaysk/kubectl-neat/releases/latest \
            | grep '"tag_name"' | sed 's/.*"v\([^"]*\)".*/\1/')
          curl -sSfL \
            "https://github.com/itaysk/kubectl-neat/releases/download/v${NEAT_VERSION}/kubectl-neat_linux_amd64.tar.gz" \
            | tar -xz -C /usr/local/bin kubectl-neat

      - name: Update kubeconfig
        run: |
          for cluster in my-api-cluster my-ws-cluster; do
            aws eks update-kubeconfig --region ap-south-1 --name "$cluster"
          done

      - name: Run kubedump refresh
        run: kubedump refresh

      - name: Commit and open PR
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git add -A
          git diff --cached --quiet && exit 0
          git config user.name  "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git checkout -b chore/kubedump-refresh
          git commit -m "chore: kubedump refresh $(date -u '+%Y-%m-%d %H:%M UTC')"
          # This workflow owns the branch, so replace whatever an earlier run left there.
          git push --force origin chore/kubedump-refresh
          open_prs=$(gh pr list --head chore/kubedump-refresh --state open --json number --jq length)
          if [ "$open_prs" -eq 0 ]; then
            gh pr create \
              --title "chore: kubedump refresh" \
              --body "Automated manifest refresh from live clusters." \
              --base main --head chore/kubedump-refresh
          fi
```

The IAM role attached to `AWS_DEPLOY_ROLE_ARN` needs `eks:DescribeCluster` to call `update-kubeconfig`, plus whatever RBAC the target cluster grants it.

## Before you rely on it

- **Role:** use a dedicated role with read-only cluster access, not one that can deploy. Limit its trust policy to the default branch.
- **OIDC subject:** look up the `sub` claim the job actually sends before writing the trust policy. Adding `environment:` to the job changes it, and some repos use a format that includes numeric IDs. If you use an environment, create it and its branch rule first.
- **PR creation:** `GITHUB_TOKEN` can't open PRs if the repo or organization blocks Actions from creating them. Instead of turning that setting on, which also lets workflows approve PRs, set `GH_TOKEN` to a GitHub App token limited to this repo's contents and pull requests. Test with no refresh PR open, because updating an existing one doesn't exercise creation.
- **Timing:** scheduled runs are best-effort and can start hours late. If you need an exact time, trigger `workflow_dispatch` from an external scheduler.
