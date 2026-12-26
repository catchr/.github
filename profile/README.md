[![Catchr connects Google Ads, LinkedIn and Shopify to BigQuery, Google Sheets and the API](https://raw.githubusercontent.com/catchr/.github/8f2f8d4dc7d746d483ae71adf3934668d3a6a208/profile/flow.svg)](https://www.catchr.io)

## Marketing data for developers and AI agents

Use Catchr to pull campaign metrics into your app, sync sales data to your warehouse, or let an AI agent investigate changes in ad spend.

**[Get started](https://docs.catchr.io/guides/getting-started/quickstart/)** · [API reference](https://docs.catchr.io/api/) · [AI & MCP](https://docs.catchr.io/ai/) · [Open Catchr](https://app.catchr.io)

### Get campaign clicks with one API call

After connecting Facebook Ads, store your workspace key in `CATCHR_API_KEY` on your server. Replace `act_111` and `1` with your [account and source IDs](https://docs.catchr.io/api/query/) to get clicks by campaign for the last seven complete days.

```bash
curl -fsS https://api.catchr.io/v1/query \
  -H "Authorization: Bearer $CATCHR_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{
    "platform": "facebook-ads",
    "accounts": [{"id": "act_111", "source_id": "1"}],
    "date": "LAST_7_DAYS",
    "fields": ["campaign_name", "clicks"],
    "format": "json"
  }'
```

Example response

```json
[{"campaign_name": "Spring sale", "clicks": 42}]
```

### Build with Catchr

| Task | Where to start |
| --- | --- |
| Find the metrics available for a platform | [Browse sources and fields](https://docs.catchr.io/sources/) |
| Send a report to Google Sheets, Looker Studio or BigQuery | [Choose a destination](https://docs.catchr.io/destinations/) |
| Ask an AI assistant which campaigns drove the biggest increase in spend | [Connect via MCP](https://docs.catchr.io/ai/) |
