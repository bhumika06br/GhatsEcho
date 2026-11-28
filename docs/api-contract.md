# API Contract (Draft)

All endpoints return JSON.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/analyze` | Analyze an uploaded audio clip and location |
| GET | `/api/summary` | Dashboard summary counts |
| GET | `/api/alerts` | Recent detections of priority/threatened species |
| GET | `/api/trends/<species>` | Monthly detections for one species |
| GET | `/api/migration` | Monthly presence for migratory species |
| GET | `/api/species` | Priority species list |

## Planned response fields

- Analyze detections: `species`, `scientific_name`, `confidence`, `start_sec`, `status`, `migrant_type`
- Summary: `species_detected`, `threatened_count`, `migratory_count`, `unknown_count`
- Alerts: `species`, `iucn_status`, `confidence`, `location`, `detected_at`
- Trends: `species`, `months`, `counts`, `trend` (`declining`, `stable`, or `increasing`)
- Migration: `species`, `months_present` (12 booleans)
- Species: `species`, `scientific_name`, `iucn_status`, `migrant_type`

This is a draft contract; verify and agree on it as a team before implementation.
