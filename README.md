# 🛒 Shopify Affiliate Tracking MVP

A lightweight affiliate / partner tracking system built with n8n and Google Sheets, with no paid affiliate platform. It tracks a partner's click, matches it to a paid Shopify order and sends a conversion postback to the partner.

The goal is to test a partner sales channel for a small e-commerce brand before paying for a full affiliate network.

## Problem

Small brands want to work with bloggers and partners but do not want to pay a monthly fee to an affiliate platform before they know the channel works. Without tracking, they cannot see which partner brought which order.

## Solution

Three flows in one workflow:

```mermaid
flowchart TB
    subgraph G1 [1 · Click tracking]
        C[Webhook: partner link] --> ID[Generate click_id]
        ID --> S1[Sheets: log click]
        S1 --> RD[Redirect to the store<br/>with click_id]
    end
    subgraph G2 [2 · Conversion]
        O[Shopify webhook<br/>orders/paid] --> P[Parse order]
        P --> H{Has click_id?}
        H -- no --> OR[Organic order, skip]
        H -- yes --> DUP{Already counted?}
        DUP -- yes --> SK[Duplicate, skip]
        DUP -- no --> FC[Find click] --> PB[Send postback<br/>to partner]
        PB --> S2[Sheets: log conversion]
    end
    subgraph G3 [3 · Test partner]
        TP[Webhook: postback receiver] --> S3[Sheets: postback log]
    end
```

## Technical highlights

- **click_id generation and redirect** directly from an n8n webhook (`Respond to Webhook` with a redirect), so no landing page is needed
- **Shopify `orders/paid` webhook**: only paid orders count, not abandoned checkouts
- **Idempotency**: a duplicate check by order ID, because Shopify can deliver the same webhook more than once
- **Organic vs partner orders** are separated, so commission is never paid on organic sales
- **Server-to-server postback** to the partner with the click_id and order data
- **Built-in mock partner** webhook to test the full cycle end to end without a real partner
- Google Sheets as the database: easy for the brand owner to read, and free

## Tech stack

n8n · Shopify (development store, webhooks) · Google Sheets · HTTP postbacks · JavaScript (Code nodes)

## How to use

1. Import `workflow.json` into n8n
2. Create a Google Sheets credential and a sheet with tabs for clicks, conversions and postbacks, then set its ID
3. In Shopify admin → **Settings → Notifications → Webhooks**, create an `Order payment` webhook pointing to `https://<your-n8n>/webhook/...` (path from the Shopify webhook node)
4. Set your store URL in the redirect node and the partner postback URL
5. Give each partner a link to the click webhook with their partner parameter

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
