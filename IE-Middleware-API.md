# IE Middleware API

## Care Teams

`GET /api/care_teams`

* Filter by provider_id parameter?

`POST /api/care_teams`

`GET /api/care_teams/:id`

## Patients

`GET /api/patients/:id/huddles`

## Huddles

### List Huddles

`GET /api/care_teams/:id/huddles`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `group_name` | string | Filters results by huddle group name |
| `patient` | string | Filters results by patient ID |
| `date` | date | Filters results by date. This is a timestamp in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`. |

#### Response

```json
[
  {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "group_name": "Interdisciplinary Huddle",
    "date": "2017-01-06T00:00:00Z",
    "practitioner": "Practitioner/576c9bcc8bd4d4bdc2ac42b5",
    "patients": [
      {
        "id": "576c9bce8bd4d4bdc2ac47c7",
        "reason": "Risk Score Warrants Discussion",
        "reason_type": "RISK_SCORE",
        "reviewed": true,
        "reviewed_at": "2017-01-06T11:20:00Z"
      }
    ]
  }
]
```

### Create Huddle

`POST /api/care_teams/:id/huddles`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `date` | timestamp | |

#### Response

```json
{
  "id": "5805a1298bd4d4495e38af3c",
  "group_name": "Huddle 2",
  "date": "2017-01-07T00:00:00Z",
  "practitioner": "Practitioner/576c9bcd8bd4d4bdc2ac45f8",
  "patients": [
    {
      "id": "576c9bce8bd4d4bdc2ac470b",
      "reason": "My reason",
      "reason_type": "MANUAL_ADDITION",
      "reviewed": false,
      "reviewed_at": null
    }
  ]
}
```

### Delete Huddle

`DELETE /api/huddles/:id`

* Patient roster must be empty before delete

### Add Patient to Huddle

`POST /api/huddles/:id`

* Patient Reason resource

### Remove Patient from huddle

`DELETE /api/huddle/:id/patient_reason/:id`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `patient` | string | |
| `reason` | string | |

#### Response

```json
{
  "id": "5805a1298bd4d4495e38af3c",
  "group_name": "Huddle 2",
  "date": "2017-01-07T00:00:00Z",
  "practitioner": "Practitioner/576c9bcd8bd4d4bdc2ac45f8",
  "patients": [
    {
      "id": "576c9bce8bd4d4bdc2ac470b",
      "reason": "My reason",
      "reason_type": "MANUAL_ADDITION",
      "reviewed": false,
      "reviewed_at": null
    },
    {
      "id": "576c9bcc8bd4d4bdc2ac4235",
      "reason": "My other reason",
      "reason_type": "MANUAL_ADDITION",
      "reviewed": false,
      "reviewed_at": null
    }
  ]
}
```
