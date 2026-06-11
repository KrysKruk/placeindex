# PlaceIndex.dev

**Developer-focused POI search API**

It provides searchable place data for attractions, restaurants, hotels, landmarks, and other real-world locations.

Cache it. Store it. Display it on any map. Reuse the photo URL. Keep the attribution metadata.

## Key features

- Developer-friendly and simple
- Rich place data with photos and source attributions
- Pay by usage, no upfront costs
- Flexible caching and data reuse policies
- Multilingual support
- Affordable pricing

## Tech Stack

- Strict TypeScript
- Bun
- React
- Postgres - user stats
- Lemon Squeezy - pay by usage, invoices
- Clerk - authentication, api keys
- Pelias - geocoding engine
- PostHog - analytics, feature flags

## Infrastructure

- VPS-3 - 8 vCPU, 24 GB RAM, 200 GB NVMe SSD - $20/month - MVP only, production infra to be specified but full in OVH VPS or Public Cloud k8s cluster
- OVH Standard Object Storage - $8.1103 Tib/month

## Data sources

1. OpenStreetMap
2. Wikimedia
3. Wikipedia
4. Overture Maps

## Licensing

https://docs.overturemaps.org/attribution/

When getting images from websites, follow Google Images rules.

## APIs

### Place search

### Nearby places

### Place details

### Autocomplete

### External ID lookup

Resolve a place from an external source ID.

## Place schema

```json
{
  "id": 3884368102,
  "location": {
    "latitude": 40.78095939820627,
    "longitude": -73.97425257892377
  },
  "details": {
    "name": "American Museum of Natural History",
    "names": {
      "cs": "Americké přírodovědné muzeum",
      "en": "American Museum of Natural History",
      "es": "Museo Americano de Historia Natural",
      "fr": "Muséum américain d'histoire naturelle",
      "he": "המוזיאון האמריקאי לתולדות הטבע",
      "it": "Museo americano di storia naturale",
      "ja": "アメリカ自然史博物館",
      "ko": "미국 자연사 박물관",
      "nl": "Amerikaans Museum van Natuurlijke Geschiedenis",
      "pl": "Amerykańskie Muzeum Historii Naturalnej",
      "pt": "Museu Americano de História Natural",
      "ru": "Американский музей естественной истории",
      "uk": "Американський музей природознавства",
      "zh": "自然历史博物馆"
    },
    "types": {
      "tourism": {
        "kind": "museum"
      }
    },
    "address": {
      "house": "180",
      "street": "Central Park West",
      "city": "New York",
      "postcode": "10024",
      "state": "NY"
    },
    "localizedAddress": "Central Park West 180, 10024 New York",
    "openingHours": {
      "periods": {
        "Sat": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Sun": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Mon": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Tue": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Wed": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Thu": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ],
        "Fri": [
          {
            "open": "10:00",
            "close": "17:30"
          }
        ]
      }
    },
    "website": "https://www.amnh.org/",
    "phoneNumbers": ["+1 212-769-5100"],
    "wheelchair": {
      "support": "yes"
    },
    "references": {
      "wikidata": "Q217717",
      "wikipedia": "en:American Museum of Natural History"
    }
  },
  "images": [
    {
      "url": "https://upload.wikimedia.org/wikipedia/commons/1/14/American_Museum_of_Natural_History_02.jpg",
      "mime": "image/jpeg",
      "width": 800,
      "height": 480,
      "description": "American Museum of Natural History",
      "license": "cc-by-sa-3.0",
      "source": "https://commons.wikimedia.org/wiki/File:American_Museum_of_Natural_History_02.jpg",
      "attributions": [
        "© <a href=\"//commons.wikimedia.org/w/index.php?title=User:Gigi_alt&amp;action=edit&amp;redlink=1\" class=\"new\" title=\"User:Gigi alt (page does not exist)\">Gigi alt</a> / <a href=\"https://creativecommons.org/licenses/by-sa/3.0\">CC BY-SA 3.0</a>"
      ]
    },
    {
      "url": "https://upload.wikimedia.org/wikipedia/commons/7/79/Amnh-logo-2023.svg",
      "mime": "image/svg+xml",
      "width": 512,
      "height": 110,
      "description": "Logo of the American Museum of Natural History. This version was used beginning in 2023.",
      "license": "cc0",
      "source": "https://commons.wikimedia.org/wiki/File:Amnh-logo-2023.svg",
      "attributions": []
    }
  ]
}
```

## Pricing

| PlaceIndex product                | Included data                                                                                                                            | Recommended price per 1,000 returned places |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------: |
| **Search**                        | Place ID, name, categories, coordinates, formatted address, source attribution                                                           |                                   **$0.10** |
| **Search + Details**              | Search fields plus normalized address, source IDs, freshness metadata, additional categories, website and contact fields where available |                                   **$0.50** |
| **Search + Gallery**              | Details plus up to five photo references and licences                                                                                    |                                   **$4.00** |
| **Additional CDN image delivery** | Resized or optimized image delivery after the included first fetch                                                                       |        **$0.50 per 1,000 image deliveries** |

## Competitors

| Provider                    |      Basic search: 1,000 POIs |  Enriched details: 1,000 POIs |          Details + one image per POI | Images available?                   | Important caveat                                                                                                                                                                          |
| --------------------------- | ----------------------------: | ----------------------------: | -----------------------------------: | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Google Places API**       |                     **$1.60** |                    **$18.60** |                           **$25.60** | Yes, strong coverage                | Rich search is $32 per 1,000 requests, Place Details Pro is $17 per 1,000, and photo media retrieval is $7 per 1,000. Google applies separate SKUs and field masks affect billing.        |
| **Foursquare Places API**   |                     **$0.75** |                    **$15.75** |                     **About $34.50** | Yes                                 | New Places API Pro calls are $15 per 1,000 after the initial free allowance. Foursquare lists photos as Premium content at $18.75 per 1,000 calls.                                        |
| **TomTom Search API**       |                     **$0.13** |               **About $2.63** |                                    — | No comparable public photo API      | POI Search and other Places endpoints are $2.50 per 1,000 requests. Good for inexpensive POI lookup, but not a photo-content substitute.                                                  |
| **Geoapify Places API**     |               **About $0.01** |               **About $0.21** |                                    — | No comparable public photo API      | Credit-based subscription pricing. This estimate uses the $59/month plan at full utilization. Geoapify is extremely cheap for open-data-derived POIs.                                     |
| **Geocode Earth**           |               **About $0.03** |         **Up to about $0.70** |                                    — | No documented photo API             | Primarily a geocoder and autocomplete provider rather than a rich POI-content API. Estimate uses its Lite plan at full utilization and conservatively assumes one details lookup per POI. |
| **Tripadvisor Content API** |           Not publicly priced |           Not publicly priced |                  Not publicly priced | Yes, up to five photos per location | Includes trusted travel photos, but current marginal pricing is shown during checkout rather than on the public documentation site. Caching is highly restrictive.                        |
| **OpenTripMap**             | **$0 for non-commercial use** | **$0 for non-commercial use** | Image field included where available | Yes, uneven coverage                | Open tourism dataset with 5,000 free requests per day for non-commercial use. The public page does not show a clear commercial self-serve price.                                          |

## Questions

- How to generate stable IDs for places?
- Can we provide a drop-in replacement for Google Places API?
- Can we include Google Place ID / TripAdvisor ID in the details?
