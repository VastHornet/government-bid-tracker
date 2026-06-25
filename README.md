[Government Bid Tracker](https://apify.com/technicaldost/government-bid-tracker?fpr=data)

# Government Contract Bid Tracker

Track government RFPs and contract opportunities from SAM.gov. Filter by keywords, NAICS codes, agencies, and set-aside types.

## 🎯 Features

- **SAM.gov Integration**: Official federal procurement database
- **NAICS Filtering**: Industry classification codes
- **Agency Filters**: DOD, HHS, DHS, NASA, and more
- **Set-Aside Types**: Small business, 8(a), HUBZone, WOSB
- **Active Only**: Filter out expired opportunities
- **Date Range**: Posted within 24h to 90 days

## 📥 Input

```
{
    "keywords": ["software", "IT services", "cloud"],
    "naicsCodes": ["541512", "541511"],
    "agencies": ["DOD", "HHS"],
    "setAside": ["SB", "8(a)"],
    "opportunityType": ["solicitation", "combined"],
    "postedWithin": "30d",
    "activeOnly": true
}
```

## 📤 Output

```
{
    "noticeId": "SOL-2024-001234",
    "title": "Cloud Infrastructure Services",
    "solicitationNumber": "W912AB-24-R-0001",
    "agency": "Department of Defense",
    "subAgency": "Army Corps of Engineers",
    "postedDate": "2024-01-10T00:00:00Z",
    "responseDeadline": "2024-02-15T17:00:00Z",
    "naicsCode": "541512",
    "setAside": "SB",
    "description": "Seeking proposals for...",
    "sourceUrl": "https://sam.gov/opp/...",
    "scrapedAt": "2024-01-15T10:30:00Z"
}
```

## 📊 Pricing

**Suggested**: $0.01 per opportunity

## ✅ Legal Compliance

Uses public SAM.gov data. All federal procurement notices are public information.

## 💡 Note

For full API access, register at SAM.gov to obtain an API key.