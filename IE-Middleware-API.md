# IE Middleware API

## Care Teams

### List Care Teams

`GET /api/care_teams`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `huddle_id` | string | Filters results by huddle ID |
| `patient_id` | string | Filters results by patient ID |

#### Response (HTTP 200)

```json
[
  {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "name": "Care Team A",
    "leader": "Jane Doe, MD",
    "created_at": "2017-01-06T00:00:00Z"
  }
]
```

### Create Care Team

`POST /api/care_teams`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of Care Team |
| `leader` | string | Name of Care Team leader |

#### Response (HTTP 201)

```json
{
  "id": "576c9bbf8bd4d4bdc2ac4189",
  "name": "Care Team A",
  "leader": "Jane Doe, MD",
  "created_at": "2017-01-06T00:00:00Z"
}
```

### Show Individual Care Team

`GET /api/care_teams/:id`

#### Response (HTTP 200)

```json
{
  "id": "576c9bbf8bd4d4bdc2ac4189",
  "name": "Care Team A",
  "leader": "Jane Doe, MD",
  "created_at": "2017-01-06T00:00:00Z"
}
```

### Update Care Team

`PUT /api/care_teams/:id`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of Care Team |
| `leader` | string | Name of Care Team leader |

#### Response (HTTP 200)

```json
{
  "id": "576c9bbf8bd4d4bdc2ac4189",
  "name": "Care Team A",
  "created_at": "2017-01-06T00:00:00Z",
  "leader": "John Doe, MD"
}
```

### Delete Care Team

`DELETE /api/care_team/:id`

### Response (HTTP 204)

_empty response_

## Patients

### List Patients

`GET /api/patients`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `huddle_id` | string | Filter by huddle ID |
| `care_team_id` | string | Filter by care team ID |
| `population_ids` | string | Filter by one or more populations (comma delimited) |
| `population_filter_method` | string | Population filter method (one of: `intersection`, `union`). Default: `intersection` |
| `sort_by` | string | Sort by options (`name`, `birthdate`, `gender`, `address`, `riskScore`, `notifications`). Up to two sort values can be passed in, separated by commas. The first value will be the primary sort |

#### Response (HTTP 200)

```json
[
  {
    "id": "576c9bcc8bd4d4bdc2ac42b5",
    "address": {
      "street": ["4691 7th Way"],
      "city": "Loyalton",
      "state": "WY",
      "postal_code": "01409"
    },
    "age": "",
    "gender": "",
    "birthDate": "",
    "name": {
      "family": "Banks9849",
      "given": "Jacqueline",
      "middle_initial": null,
      "full": "Jacqueline Banks9849"
    },
    "next_huddle_id": "576c9bbf8bd4a4bdc2ac2038"
  }
]
```

### Show Individual Patient

`GET /api/patients/:id`

#### Response (HTTP 200)

```json
{
  "id": "576c9bcc8bd4d4bdc2ac42b5",
  "address": {
    "street": ["4691 7th Way"],
    "city": "Loyalton",
    "state": "WY",
    "postal_code": "01409"
  },
  "age": "",
  "gender": "",
  "birthDate": "",
  "name": {
    "family": "Banks9849",
    "given": "Jacqueline",
    "middle_initial": null,
    "full": "Jacqueline Banks9849"
  },
  "next_huddle_id": "576c9bbf8bd4a4bdc2ac2038"
}
```

## Huddles

### List Huddles

`GET /api/care_teams/:id/huddles`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `patient_id` | string | Filters results by patient ID |
| `date` | date | Filters results for huddles that occur on the date. Expected to be a ISO 8601 formatted date without timestamp: `YYYY-MM-DD` |

#### Response (HTTP 200)

```json
[
  {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "date": "2017-01-06",
    "care_team_id": "576c9bcc8bd4d4bdc2ac42b5",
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

### Add Patient to Huddle

`POST /api/care_teams/:id/huddles`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `date` | date | The date the huddle will occur on. Expected to be a ISO 8601 formatted date without timestamp: `YYYY-MM-DD` |
| `patient_id` | string | The patient to add |

#### Behavior

If a huddle on the given date does not exist for the care team it will be created and the patient added to it. If a huddle already exists then the patient is added to it.

#### Response (HTTP 201 on huddle create, HTTP 200 on huddle update)

```json
{
  "id": "5805a1298bd4d4495e38af3c",
  "date": "2017-01-07",
  "care_team_id": "576c9bcc8bd4d4bdc2ac42b5",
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

### Remove Patient from huddle

`DELETE /api/huddle/:id/patients/:patient_id`

#### Behavior

If the patient being removed is the last patient in the huddle, then the huddle will be deleted as well.

#### Response (HTTP 200) - patient is not the last patient in the huddle

```json
{
  "id": "5805a1298bd4d4495e38af3c",
  "date": "2017-01-07",
  "care_team_id": "576c9bcc8bd4d4bdc2ac42b5",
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

#### Response (HTTP 204) - patient was the last patient in the huddle

_empty response_
