# ClinicalTrials.gov JSON API — a cheatsheet

![Clinical Trials Data Has a Free JSON API](assets/banner-1.png)

The US National Library of Medicine runs a free, **keyless** v2 API over its registry of **500,000+ clinical studies**. No sign-up, no API key, no paid tier — every endpoint below works anonymously.

Base URL: `https://clinicaltrials.gov/api/v2/studies`

## Query parameters

| Param | Meaning | Example |
|---|---|---|
| `query.cond` | Condition / disease (Essie expression syntax). | `query.cond=lung+cancer` |
| `query.intr` | Intervention / drug / treatment. | `query.intr=semaglutide` |
| `query.spons` | Lead sponsor or collaborator name. | `query.spons=Pfizer` |
| `query.term` | Free-text search across fields. | `query.term=obesity+AND+phase2` |
| `filter.overallStatus` | Comma-separated status filter (`RECRUITING`, `COMPLETED`, `TERMINATED`, …). | `filter.overallStatus=RECRUITING` |
| `pageSize` | Studies per page — default **10**, max **1000**. | `pageSize=100` |
| `pageToken` | Cursor for the next page, from `nextPageToken` in the previous response. | `pageToken=eyJ2IjoxfQ` |
| `countTotal` | Set `true` on the first request for a `totalCount` in the response. | `countTotal=true` |
| `fields` | Comma-separated field list to shrink the payload. | `fields=NCTId,BriefTitle,OverallStatus` |

## Examples

```bash
# Recruiting trials for a drug, with a total count
curl "https://clinicaltrials.gov/api/v2/studies?query.intr=semaglutide&filter.overallStatus=RECRUITING&pageSize=20&countTotal=true"

# Trials sponsored by a specific company
curl "https://clinicaltrials.gov/api/v2/studies?query.spons=Pfizer&pageSize=50"

# Free-text search, narrower payload
curl "https://clinicaltrials.gov/api/v2/studies?query.term=obesity+AND+phase2&fields=NCTId,BriefTitle,OverallStatus,LeadSponsorName"

# Page through a full result set (cursor-based — not a numeric offset)
curl "https://clinicaltrials.gov/api/v2/studies?query.cond=diabetes&pageSize=1000&pageToken=eyJ2IjoxfQ"
```

## Response shape

Studies nest under `protocolSection`; the top level carries `nextPageToken` (pagination cursor) and, with `countTotal=true`, `totalCount`:

```json
{
  "studies": [
    {
      "protocolSection": {
        "identificationModule": { "nctId": "NCT07091500", "briefTitle": "..." },
        "statusModule": { "overallStatus": "RECRUITING" },
        "designModule": { "phases": ["PHASE2"], "studyType": "INTERVENTIONAL" },
        "sponsorCollaboratorsModule": { "leadSponsor": { "name": "..." } },
        "conditionsModule": { "conditions": ["..."] },
        "armsInterventionsModule": { "interventions": [{ "type": "DRUG", "name": "..." }] },
        "eligibilityModule": { "sex": "ALL", "minimumAge": "18 Years", "maximumAge": "65 Years" },
        "contactsLocationsModule": { "locations": [{ "country": "United States" }] }
      }
    }
  ],
  "nextPageToken": "eyJ2IjoxfQ",
  "totalCount": 1234
}
```

## Fields people actually query

- **Identity** — `nctId`, `briefTitle`, `officialTitle`
- **Status & design** — `overallStatus`, `phases`, `studyType`, `enrollmentInfo.count`
- **Dates** — `startDateStruct`, `completionDateStruct`, `lastUpdatePostDateStruct`
- **Sponsors** — `leadSponsor.name`, `collaborators[].name`
- **Clinical** — `conditions[]`, `interventions[]` (typed, e.g. `DRUG: Semaglutide`), `briefSummary`
- **Eligibility** — `sex`, `minimumAge`, `maximumAge`, `healthyVolunteers`
- **Geography** — `locations[]` (country, facility)

## Notes

1. Pagination is **cursor-based** (`pageToken`/`nextPageToken`) — you cannot jump to an arbitrary page number.
2. No published hard rate limit for anonymous use, but batch and cache rather than polling aggressively.
3. `query.*` params use Essie expression syntax — you can combine terms with `AND`/`OR`/`NOT` and parenthesize, e.g. `(head OR neck) AND pain AND NOT "back pain"`.
4. Data is registry metadata, not medical advice — verify against the official study record (`https://clinicaltrials.gov/study/<nctId>`) before any clinical or investment decision.

---

If you'd rather skip the pagination loop and module-flattening, the [ClinicalTrials.gov Scraper](https://apify.com/ponderable_hydrometer/clinicaltrials-scraper) on Apify wraps exactly these endpoints — condition/intervention/sponsor/status filters in, one flat row per study out.

📖 Full write-up: **[dev.to/ronin13](https://dev.to/ronin13)** — "Clinical Trials Data Has a Free JSON API"
