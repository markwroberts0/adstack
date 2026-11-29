# Adstack

**Terraform for Google Ads.**

Keep your ad campaigns in Git. Define budgets, keywords and ad copy in YAML, review the diff before anything changes, and apply the plan to your ad account. Adstack is an open-source CLI with an offline sandbox and an MCP server for AI assistants.

[![CI](https://github.com/markwroberts0/adstack/actions/workflows/ci.yml/badge.svg)](https://github.com/markwroberts0/adstack/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/adstack.svg)](https://pypi.org/project/adstack/)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/markwroberts0/adstack/blob/main/LICENSE)

[Quick start](#quick-start) · [Example YAML](#configuration) · [Connect Google Ads](#connect-google-ads) · [MCP setup](#use-with-ai-assistants-mcp) · [How it works](#how-it-works)

Say you want to raise a campaign's daily budget from $10 to $20. Change one line of YAML and run `adstack plan`. The plan shows you exactly what you're approving:

```diff
    campaign search
      ~ daily budget
            amount: 10.00 USD -> 20.00 USD

Applying this plan also requires explicit permission:
 --allow-budget-increase    a budget or bid on an existing resource will increase

Plan: 0 to add, 1 to change, 0 to remove.
```

Commit the configuration, review it in a pull request, then apply a saved plan. If someone edits the account by hand, the next plan picks up drift in the managed settings.

**Status: alpha.** Google Ads Search campaigns with manual CPC bidding are supported today. Plan and apply are tested against the local sandbox; the REST integration has not yet been exercised against a live Google Ads account. Start with a [Google Ads test account](https://developers.google.com/google-ads/api/docs/best-practices/test-accounts) before using real campaigns.

## Quick start

Try the entire workflow without a Google Ads account, API credentials or ad spend. Requires Python 3.11+.

```bash
pip install adstack

adstack init my-ads
adstack validate my-ads
adstack plan my-ads --sandbox --out launch.plan.json
adstack apply launch.plan.json         # review the plan and type 'yes'
adstack plan my-ads --sandbox          # No changes.
```

To reproduce the budget diff above, change `daily_budget: 10.00` to `daily_budget: 20.00` in `my-ads/adstack.yaml` and run `adstack plan my-ads --sandbox` again.

The sandbox lives in `.adstack/sandbox/` in the current directory. It executes the same operations Adstack sends to Google and enforces the request rules Adstack relies on. It doesn't review ads, serve them or spend money. Two complete examples are in [`examples/`](https://github.com/markwroberts0/adstack/tree/main/examples/).

## Why use Adstack?

- **Campaigns in version control.** Budgets, keywords, ads and targeting are reviewable YAML. Use pull requests and CI to review changes.
- **Plan before applying.** Every plan reads the account, compares the managed resources with your configuration and lists the changes. Saved plans are re-verified against the account before applying.
- **Spending safeguards.** New campaigns start paused. Enabling a campaign, increasing a budget or bid, and editing a serving campaign each require an explicit flag. Adstack never deletes campaigns, ad groups, keywords or ads.
- **AI assistants with limits.** The MCP server can validate configurations, plan changes and read reports. Applying to a real account is disabled unless explicitly enabled.
- **No local state file.** Namespaced campaign names define ownership; Adstack leaves campaigns outside its namespace alone.

## Configuration

A configuration is one YAML file, or a directory of YAML files that are merged (like a Terraform module):

```yaml
version: 1

provider:
  google_ads:
    namespace: example          # campaigns are named adstack:example:<campaign id>
    currency: USD               # must match the account
    customer_id: 123-456-7890   # optional: pin the account in code review

ad_templates:
  running-shoes:
    final_url: https://www.example.com/running-shoes
    headlines: [Running Shoes For Every Pace, Free Returns On All Shoes, Find Your Perfect Fit]
    descriptions:
      - Road, trail and track shoes from leading brands. Free shipping on orders over $50.
      - Not the right fit? Return any pair within 60 days for a full refund.

campaigns:
  - id: running-shoes
    status: PAUSED
    daily_budget: 25.00
    default_cpc: 1.10
    locations: [2840]                     # United States
    negative_keywords: ['"free"', '"jobs"']
    ad_groups:
      - id: road
        ad_template: running-shoes
        keywords: ['[road running shoes]', '[running shoes for men]']
```

Every option is described in [docs/configuration.md](https://github.com/markwroberts0/adstack/blob/main/docs/configuration.md).

## Commands

| Command | What it does |
| --- | --- |
| `adstack init [DIR]` | Write an annotated starter configuration. |
| `adstack validate [PATH]` | Check the configuration offline. |
| `adstack plan [PATH] [--out FILE]` | Read the account and show what would change. Changes nothing. `--prune` also pauses or removes managed resources that are no longer configured; `--validate` asks the platform to validate the changes too; `--detailed-exitcode` exits 2 when there are changes. |
| `adstack apply PLAN_FILE` | Apply a saved plan after verifying the account hasn't changed since it was made. |
| `adstack apply [PATH]` | Plan, then apply after you type `yes` (or `--auto-approve`). |
| `adstack destroy [PATH]` | Pause every campaign Adstack manages. Nothing is deleted. |
| `adstack show PLAN_FILE` | Display a saved plan (`--json` for machines). |
| `adstack state list [PATH]` | List what Adstack manages in the account. |
| `adstack report performance\|search-terms [PATH]` | Clicks, cost and conversions for the last 7, 14 or 30 days. |
| `adstack mcp` | Run the MCP server over stdio. |

`PATH` defaults to the current directory. Add `--sandbox` (or set `ADSTACK_SANDBOX=1`) to use the local sandbox account.

Applying also needs an explicit flag when a plan would:

| Flag | Needed when |
| --- | --- |
| `--allow-enable` | a paused campaign starts serving |
| `--allow-budget-increase` | a budget or bid on an existing campaign or ad group increases |
| `--allow-live-changes` | anything changes in a campaign that is serving now |

Plan files and receipts (written to `.adstack/receipts/` after every apply) are never overwritten. Treat them as private operational data.

## Connect Google Ads

Adstack uses the Google Ads REST API (v26). Since September 9, 2026, API access belongs to the Google Cloud project behind your OAuth credentials; a developer token is no longer needed.

1. In [Google Cloud Console](https://console.cloud.google.com/apis/library/googleads.googleapis.com), select or create a project and enable the Google Ads API.
2. Request an [access level](https://developers.google.com/google-ads/api/docs/api-policy/access-levels) for the project. Test access works only with Google Ads test accounts; start there if you can.
3. Configure the OAuth consent screen and create a Desktop OAuth client. The Google user who authorizes it must have access to the Google Ads account. Obtain a refresh token with the `https://www.googleapis.com/auth/adwords` scope ([Google's OAuth guide](https://developers.google.com/google-ads/api/docs/oauth/overview)). While an external consent screen is in Testing mode, refresh tokens can expire after seven days.
4. Set the credentials in your environment or secret manager. Never commit them. See [`.env.example`](https://github.com/markwroberts0/adstack/blob/main/.env.example).

```bash
export GOOGLE_ADS_CUSTOMER_ID=123-456-7890        # or provider.google_ads.customer_id
export GOOGLE_ADS_CLIENT_ID='...'
export GOOGLE_ADS_CLIENT_SECRET='...'
export GOOGLE_ADS_REFRESH_TOKEN='...'
# export GOOGLE_ADS_LOGIN_CUSTOMER_ID=111-222-3333  # only when using a manager account
# export GOOGLE_ADS_ACCESS_TOKEN='...'              # alternative: a short-lived access token
```

Then use the commands without `--sandbox`. Before enabling a campaign, check billing, ad policy status, landing pages and conversion tracking in Google Ads: Adstack doesn't manage those.

## Use with AI assistants (MCP)

Install the MCP extra and connect your client. For example, in Claude Code:

```bash
pip install "adstack[mcp]"
claude mcp add adstack -- adstack mcp --sandbox --root /path/to/your/ads    # Claude Code, sandbox
```

The server's tools are `validate`, `plan`, `show_plan`, `state`, `report` and `example_config`. A configuration can be a path inside `--root` or YAML text. The `apply` tool appears only with `--sandbox` or `--allow-apply`. It accepts only a plan the server created, requires the account ID as confirmation and the same permission flags as the CLI, and re-verifies the plan against the live account. See [docs/mcp.md](https://github.com/markwroberts0/adstack/blob/main/docs/mcp.md) for Claude Desktop and other clients.

## Use in CI

Run offline validation (and, if you choose, a plan) on every pull request, and apply reviewed plans deliberately:

```yaml
# .github/workflows/ads.yml in the repository that holds your configuration
on: pull_request
permissions:
  contents: read
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install adstack
      - run: adstack validate ads/
```

Planning against the real account needs credentials. Don't expose them to workflows that run untrusted pull request code.

## How it works

Adstack keeps no state file. A campaign's identity is its name, `adstack:<namespace>:<campaign id>`, so every campaign in the namespace is managed and every other campaign is ignored. Each plan reads the account, compares it with the configuration, and lists every change, blocker and required permission. Applying sends one atomic request. The details, including what Adstack deliberately doesn't manage, are in [docs/how-it-works.md](https://github.com/markwroberts0/adstack/blob/main/docs/how-it-works.md).

## Roadmap

- More providers: Microsoft Advertising, Meta, LinkedIn.
- More Google Ads features: other bidding strategies, phrase and broad keywords in ad groups, display paths, assets, ad schedules.
- Importing existing campaigns into configuration.
- A JSON Schema for editor completion and validation.

Ideas and pull requests are welcome.

## Contributing

See [CONTRIBUTING.md](https://github.com/markwroberts0/adstack/blob/main/CONTRIBUTING.md). Please report security issues privately, as described in [SECURITY.md](https://github.com/markwroberts0/adstack/blob/main/SECURITY.md).

## License

[Apache License 2.0](https://github.com/markwroberts0/adstack/blob/main/LICENSE).
