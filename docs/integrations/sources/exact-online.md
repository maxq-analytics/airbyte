# Exact Online

This page contains the setup guide and reference information for the [Exact Online](https://www.exact.com/) source connector. The connector reads data from the Exact Online REST API using OAuth 2.0.

## Prerequisites

- An Exact Online app registered in the client's license (App Center), with a redirect URI configured
- The app's Client ID and Client Secret
- A refresh token obtained by completing the OAuth consent flow for that app
- The division ID the connecting user has access to (`current_division`), used as the entry point; every division the user can access is synced

## Setup guide

### Step 1: Register an Exact Online app

Register an app in the client's own Exact license (App Center of their country). Registering requires the "Manage subscription" right in that license. A test app can only be authorized by users of the license that registered it.

### Step 2: Authorize the app and get a refresh token

Complete the OAuth consent flow (`https://start.exactonline.<tld>/api/oauth2/auth`) to obtain an authorization code, then exchange it at `https://start.exactonline.<tld>/api/oauth2/token` for an access token and refresh token.

### Step 3: Set up the connector in Airbyte

1. In Airbyte, create a new source and select **Exact Online**.
2. Enter the **Client ID**, **Client Secret**, and **Refresh Token**.
3. Enter the **Current Division** (an integer division ID the connecting user can access).
4. Optionally set **Lookback days** to re-read that many days before the saved bookmark on each incremental sync, to catch rows Exact saved late (default `1`).
5. Click **Set up source**.

## Supported streams

| Stream | Primary key |
|---|---|
| `system__divisions` | `Code` |
| `bulk_crm__accounts` | `ID` |
| `subscription__subscriptions` | `EntryID` |
| `subscription__subscription_lines` | `ID` |
| `financial__gl_classifications` | `ID` |
| `financial__gl_accounts` | `ID` |
| `bulk_financial__transaction_lines` | `ID` |
| `sync__deleted` | `ID` |
| `financial__gl_account_classification_mappings` | `ID` |

`system__divisions` lists every division the connecting user can access; the other streams are partitioned by division. Most streams sync incrementally on the `Modified` field; `sync__deleted` syncs incrementally on `DeletedDate` and returns deletion records across Exact's entities.

## Changelog

<details>
  <summary>Expand to review</summary>

| Version | Date       | Pull Request | Subject                          |
|---------|------------|---------------|-----------------------------------|
| 0.2.1   | 2026-12-16 |               | Add configurable lookback window for incremental streams; make `sync__deleted` incremental |
| 0.2.0   | 2026-11-30 |               | Add `financial__gl_account_classification_mappings` stream and additional fields to existing streams |
| 0.1.0   | 2026-11-30 |               | New Source: Exact Online           |

</details>
