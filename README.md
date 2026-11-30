# Privacy Policy & Terms Change Explainer (AI)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/policy-change-explainer) ![Pricing](https://img.shields.io/badge/pricing-pay%20per%20result-green) ![AI](https://img.shields.io/badge/AI-LLM%20powered-purple)

Compares any privacy policy, terms of service or cookie policy with its earlier version from the Internet Archive and explains, clause by clause, what changed for users: AI training, data sharing, arbitration, fees, retention. Pay per page compared.

**Run it on Apify (no install, no API key to manage):** [Privacy Policy & Terms Change Explainer (AI)](https://apify.com/phonic_lily/policy-change-explainer)

## Example input
```json
{
  "urls": [
    "https://stripe.com/privacy",
    "https://www.dropbox.com/terms",
    "https://zoom.us/privacy"
  ]
}
```

## Example output (real run, shortened)
```json
{
  "url": "https://stripe.com/privacy",
  "current_checked_at": "2026-11-26T15:17:45.617Z",
  "requested_date": "2025-11-26",
  "earlier_version_date": "2025-11-26",
  "earlier_version_url": "https://web.archive.org/web/20251126133312/https://stripe.com/privacy",
  "paragraphs_removed": 85,
  "paragraphs_added": 134,
  "paragraphs_current": 283,
  "materiality": "material",
  "changes": [
    {
      "topic": "data collection",
      "what_changed": "The definition and scope of Financial Partners and Service Providers were expanded to include more types of payment-related entities and services.",
      "before": "\"Financial Partners\" are financial institutions, banks, and other partners such as payment method acquirers, payout providers, and card networks that we partner with to provide the Services.",
      "after": "\"Financial Partners\" are financial institutions, banks, and other partners such as payment method acquirers, payment intermediaries, payment aggregators, payout providers, payment method providers, payment processors, and card networks that we partner with, directly or indirectly, to provide the Se…",
      "impact": "Users may have their data shared with a broader range of payment intermediaries and third parties assisting Stripe service provision.",
      "direction": "worse for users"
    },
    {
      "topic": "data collection",
      "what_changed": "Added explanation of 'Service Provider' role as third parties processing personal data on behalf of Stripe for services like cloud infrastructure and fraud screening.",
      "before": null,
      "after": "\"Service Provider\" means any third party who processes Personal Data on behalf of Stripe to assist us in providing the Services...",
      "impact": "Stripe now explicitly acknowledges more third parties processing user data, possibly increasing data sharing breadth.",
      "direction": "worse for users"
    },
    {
      "topic": "AI and model training",
      "what_changed": "Introduced Agentic Payments service allowing AI agents or automated software to make purchases on user's behalf, involving sharing payment credentials and transaction data with these agents.",
      "before": null,
      "after": "Stripe offers services that allow you to authorize an AI agent, AI platform, or other automated software program (“agent operator”) to initiate purchases and payments on your behalf... Stripe may share your payment credential and/or the associated token, and relevant transaction data, with the agen…",
      "impact": "Users can authorize AI agents for payments, but their personal and transaction data is shared with multiple parties including AI operators.",
      "direction": "worse for users"
    },
    {
      "topic": "data collection",
      "what_changed": "Financial Connections service updated to clarify data accessed with user consent, usage solely to fulfill requested service, and explicit statement that bank data is not used for marketing without separate consent.",
      "before": "You can also share and save bank account details to your Link account using Stripe’s Financial Connections product... You can ask us to cease the collection of such data at any time.",
      "after": "With your consent, Stripe's Financial Connections service allows you to link your bank account... Stripe uses this data solely to fulfill the service you requested... Bank account data is not used for Stripe's own marketing without your separate consent. You may revoke your bank connection at any t…",
      "impact": "Users get clearer assurances about the purpose and consent for bank data use and easier options to revoke consent.",
      "direction": "better for users"
    }
  ],
  "summary": "Stripe expanded the range of third parties involved in processing your data, including AI agents for payments, increasing data sharing breadth; however, you now have clearer control to revoke AI agent authorizations and bank account connections. The policy adds new services like blockchain payments…",
  "ai_model": "openai/gpt-4.1-mini",
  "ai_tokens": 6997
}
```
Full items: [`example-output.json`](example-output.json).

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/policy-change-explainer').call(run_input={"urls": ["https://stripe.com/privacy", "https://www.dropbox.com/terms", "https://zoom.us/privacy"]})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~policy-change-explainer/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d @example-input.json
```
It also works as a tool for AI agents through the Apify MCP server: `https://mcp.apify.com?tools=phonic_lily/policy-change-explainer`.

## Use this tool when…

- you must tell customers, a DPO or a legal team **what a vendor changed** in its privacy policy or terms of service;
- you track **AI training, data sharing or arbitration clauses** across the SaaS tools your company uses;
- you write about tech platforms and need **dated, quoted evidence** of a policy change.

## What it does

For each policy page you give, the Actor:

1. reads the **current** page;
2. fetches the **earlier version** from the Internet Archive (Wayback Machine), closest to the date you choose (default: 180 days ago);
3. keeps only the clauses that were **removed or added** (pure reformatting is ignored);
4. has an AI model explain each real change: topic, exact quotes before and after, what it means for users, and whether it is **better or worse for users**;
5. rates the whole update: `none`, `minor`, `material` or `major`.

If no clause changed, you get `materiality: none` without any AI call.

## Quick start

```json
{
  "urls": ["https://stripe.com/privacy", "https://www.dropbox.com/terms"],
  "compareDaysAgo": 180,
  "outputLanguage": "English"
}
```

## Output (one item per page)

| field | meaning |
|---|---|
| `materiality` | none / minor / material / major |
| `changes[]` | `topic`, `what_changed`, `before`, `after` (exact quotes), `impact`, `direction` |
| `summary` | two or three sentences a user can act on |
| `earlier_version_date`, `earlier_version_url` | the archived version used, with its link (your evidence) |
| `paragraphs_removed`, `paragraphs_added` | size of the change |

Topics: data collection, data sharing and sale, AI and model training, retention, user rights, children, location and tracking, cookies and ads, payment and fees, cancellation and refunds, liability and warranty, dispute resolution and arbitration, account termination, content licence, jurisdiction.

## Honest scope

- Pages built only in the browser (almost no text in the HTML) are skipped and **not billed**.
- A page the Internet Archive never saved near your date is skipped and **not billed**.
- The AI explains the text it is given; it is not legal advice. The quotes and the archive link let you check every claim.

## Pricing

Pay per page compared. The AI call runs through Apify's OpenRouter integration and is billed to your Apify account at OpenRouter rates (a few tenths of a cent per page with the default model).

## Run it every week

Schedule it in Apify on the 20 vendors you depend on with `compareDaysAgo: 7`: you get a weekly list of what changed, or `none`.

## More AI research Actors

- [EU Tender Bid/No-Bid Qualifier](https://apify.com/phonic_lily/tender-bid-qualifier): scores EU public tenders (TED) against your company profile: go, no-go or check.
- [Datasheet to Specs](https://apify.com/phonic_lily/datasheet-to-specs): turns any product PDF datasheet into structured JSON specifications.
- [Company Tech Stack & Hiring Signals](https://apify.com/phonic_lily/job-posting-tech-signals): reads a company's open jobs and returns its tech stack, teams hiring and buying signals.
- [Podcast & YouTube Sponsor Finder](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder): lists the sponsors of any podcast or YouTube channel, with codes, counts and dates.

## Data sources
- **Internet Archive**: https://archive.org/wayback/available (Wayback Machine availability API, public)
- **Policy pages**: fetched live from the URLs you give

## Feedback
Found a wrong result or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/policy-change-explainer.html](https://adminglobalcostdata.github.io/datasets/policy-change-explainer.html).

Same theme:
- [EU Tender Bid Qualifier: Go/No-Go on TED Tenders](https://github.com/adminglobalcostdata/tender-bid-qualifier)
- [PDF Datasheet to Specs JSON: Any Manufacturer (AI)](https://github.com/adminglobalcostdata/datasheet-to-specs)
- [Company Tech Stack & Hiring Signals from Job Posts](https://github.com/adminglobalcostdata/job-posting-tech-signals)
- [Podcast & YouTube Sponsor Finder - Ads, Codes](https://github.com/adminglobalcostdata/podcast-youtube-sponsor-finder)
