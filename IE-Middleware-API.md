# Intervention Engine API

## Table of Contents

| Name | GET | POST | PUT | DELETE |
|------|-----|------|-----|--------|
| [Care Teams](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#care-teams) | * [List Care Teams](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-care-teams)<br> * [Show Individual Care Team](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#show-individual-care-team) | * [Create Care Team](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#create-care-team) | * [Update Care Team](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#update-care-team) | * [Delete Care Team](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#delete-care-team)
| [Patients](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#patients) | * [List Patients](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-patients)<br> * [Show Individual Patient](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#show-individual-patient)<br> * [List Printable Patients](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-printable-patients) |
| [Huddles](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#huddles) | * [List Huddles](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-huddles) | * [Add Patient to Huddle](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#add-patient-to-huddle) | | * [Remove Patient from Huddle](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#remove-patient-from-huddle) |
| [Populations](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#populations) | * [List Populations](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-populations)<br>* [Show Individual Population](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#show-individual-population) | * [Create Population](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#create-population)<br> * [Get Filter Builder Counts](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#get-filter-builder-counts) | * [Update Population](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#update-population) | * [Delete Population](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#delete-population) |
| [Risk Assessments](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#risk-assessments) | * [List Risk Services](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-risk-services)<br> * [List Risk Assessments](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-risk-assessments)<br> * [List Risk Assessment Events](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-risk-assessment-events)<br> * [List Risk Assessment Breakdown](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#list-risk-assessment-breakdown)<br>| * [Bulk Update Risk Assessments](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#bulk-update-risk-assessments) |
| [Events](https://github.com/intervention-engine/frontend-react/wiki/IE-Middleware-API#events) | * [List Events](https://github.com/intervention-engin/frontend-react/wiki/IE-Middleware-API#list-events)<br> |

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
{
  "care_teams": [
    {
      "id": "576c9bbf8bd4d4bdc2ac4189",
      "name": "Care Team A",
      "leader": "Jane Doe, MD",
      "created_at": "2017-01-06T00:00:00Z"
    }
  ]
}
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
  "care_team": {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "name": "Care Team A",
    "leader": "Jane Doe, MD",
    "created_at": "2017-01-06T00:00:00Z"
  }
}
```

### Show Individual Care Team

`GET /api/care_teams/:id`

#### Response (HTTP 200)

```json
{
  "care_team": {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "name": "Care Team A",
    "leader": "Jane Doe, MD",
    "created_at": "2017-01-06T00:00:00Z"
  }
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
  "care_team": {
    "id": "576c9bbf8bd4d4bdc2ac4189",
    "name": "Care Team A",
    "created_at": "2017-01-06T00:00:00Z",
    "leader": "John Doe, MD"
  }
}
```

### Delete Care Team

`DELETE /api/care_team/:id`

#### Response (HTTP 204)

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
| `sort_by` | string | Sort by options (`name`, `birthdate`, `gender`, `address`, `riskScore`, `notifications`). Up to two sort values can be passed in, separated by commas. The first value will be the primary sort. A `+` can be prepended to an option to sort ascending. A `-` can be prepended to an option to sort descending. (e.g., `sort_by=-name,age` would sort by name descending as primary and age ascending as secondary) |
| `search_term` | string | Search term to filter patients by name |
| `page` | number | The page to get, default: `1` |
| `per_page` | number | How many records to fetch per page, default: `10` |

#### Response (HTTP 200)

```json
{
  "patients": [
    {
      "id": "576c9bcc8bd4d4bdc2ac42b5",
      "address": {
        "street": ["4691 7th Way"],
        "city": "Loyalton",
        "state": "WY",
        "postal_code": "01409"
      },
      "age": 34,
      "gender": "female",
      "birthDate": "1982-07-21",
      "name": {
        "family": "Banks9849",
        "given": "Jacqueline",
        "middle_initial": null,
        "full": "Jacqueline Banks9849"
      },
      "next_huddle_id": "576c9bbf8bd4a4bdc2ac2038",
      "recent_risk_assessments": [
        {
          "id": "576c9bcf8bd4d4bdc2ac481c",
          "risk_assessment_group_id": "576c9bcc8bd4d4bdc2ac429d",
          "date": "2016-01-01",
          "value": 3
        }
      ]
    }
  ],
  "meta": {
    "current_page": 1,
    "next_page": 2,
    "prev_page": null,
    "total_pages": 9,
    "total_count": 86,
    "offset": 0
  }
}
```

### Show Individual Patient

`GET /api/patients/:id`

#### Response (HTTP 200)

```json
{
  "patient": {
    "id": "576c9bcc8bd4d4bdc2ac42b5",
    "address": {
      "street": ["4691 7th Way"],
      "city": "Loyalton",
      "state": "WY",
      "postal_code": "01409"
    },
    "age": "34",
    "gender": "female",
    "birthDate": "1982-07-21",
    "name": {
      "family": "Banks9849",
      "given": "Jacqueline",
      "middle_initial": null,
      "full": "Jacqueline Banks9849"
    },
    "next_huddle_id": "576c9bbf8bd4a4bdc2ac2038",
    "active_conditions": [
      {
        "name": "Liver Cancer",
        "start_date": "2015-12-14",
        "end_date": null
      },
      {
        "name": "Bronchitis",
        "start_date": "2012-05-30",
        "end_date": null
      }
    ],
    "active_medications": [
      {
        "name": "Sorafenib Oral Tablet",
        "start_date": "2010-04-01",
        "end_date": null
      }
    ],
    "active_allergies": [
      {
        "name": "Peanut",
        "start_date": "1987-01-01",
        "end_date": null
      }
    ]
  }
}
```

### List Printable Patients

`GET /api/patients/print`

### Parameters

| Name | Type | Description |
|------|------|-------------|
| `risk_assessment_group_id` | string | Filter by risk assessment group ID |
| `huddle_id` | string | Filter by huddle ID |
| `care_team_id` | string | Filter by care team ID |
| `population_ids` | string | Filter by one or more populations (comma delimited) |
| `population_filter_method` | string | Population filter method (one of: `intersection`, `union`). Default: `intersection` |
| `sort_by` | string | Sort by options (`name`, `birthdate`, `gender`, `address`, `riskScore`, `notifications`). Up to two sort values can be passed in, separated by commas. The first value will be the primary sort. A `+` can be prepended to an option to sort ascending. A `-` can be prepended to an option to sort descending. (e.g., `sort_by=-name,age` would sort by name descending as primary and age ascending as secondary) |
| `search_term` | string | Search term to filter patients by name |

### Response (HTTP 200)

```json
{
  "patients": [
    {
      "id": "576c9bcc8bd4d4bdc2ac42b5",
      "age": 34,
      "gender": "female",
      "name": "Jacqueline Banks9849",
      "next_huddle": {
        "id": "576c9bce8bd4d4bdc2ac47c7",
        "reason": "Risk Score Warrants Discussion",
        "reason_type": "RISK_SCORE",
        "reviewed": true,
        "reviewed_at": "2017-01-06T11:20:00Z"
      },
      "recent_risk_assessment": {
        "id": "576c9bcf8bd4d4bdc2ac481c",
        "risk_assessment_group_id": "576c9bcc8bd4d4bdc2ac429d",
        "date": "2016-01-01",
        "value": 3
      }
    }
  ]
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
{
  "huddles": [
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
}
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
  "huddle": {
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
}
```

### Remove Patient from Huddle

`DELETE /api/huddle/:id/patients/:patient_id`

#### Behavior

If the patient being removed is the last patient in the huddle, then the huddle will be deleted as well.

#### Response (HTTP 200) - patient is not the last patient in the huddle

```json
{
  "huddle": {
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
}
```

#### Response (HTTP 204) - patient was the last patient in the huddle

_empty response_

## Populations

### List Populations

`GET /api/populations`

#### Response (HTTP 200)

```json
{
  "populations": [
    {
      "id": "2805a12a8bd4d4d95e38a43c",
      "name": "Age 65 and under"
    }
  ]
}
```

### Show Individual Population

`GET /api/populations/:id`

#### Response (HTTP 200)

```json
{
  "population": {
    "id": "2805a12a8bd4d4d95e38a43c",
    "name": "Age 65 and under",
    "filters": [
      {
        "filter_type": "age",
        "time_unit": "years",
        "comparator": "between",
        "range": {
          "low": 0,
          "high": 65
        }
      },
      {
        "filter_type": "gender",
        "value": "male"
      },
      {
        "filter_type": "condition",
        "codes": [
          {
            "system": "IDC-9",
            "code": "427.31"
          }
        ]
      },
      {
        "filter_type": "encounter",
        "codes": [
          {
            "system": "IDC-9",
            "code": "427.31"
          }
        ]
      }
    ]
  }
}
```

### Create Population

`POST /api/populations`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | The population name |
| `filters` | string | JSON encoded filter representation |

#### Response (HTTP 201)

```json
{
  "population": {
    "id": "2805a12a8bd4d4d95e38a43c",
    "name": "Age 65 and under",
    "filters": [
      {
        "filter_type": "age",
        "time_unit": "years",
        "comparator": "between",
        "range": {
          "low": 0,
          "high": 65
        }
      }
    ]
  }
}
```

### Update Population

`PUT /api/populations/:id`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | The population name |
| `filters` | string | JSON encoded filter representation |

#### Response (HTTP 200)

```json
{
  "population": {
    "id": "2805a12a8bd4d4d95e38a43c",
    "name": "Age 70 and under",
    "filters": [
      {
        "filter_type": "age",
        "time_unit": "years",
        "comparator": "between",
        "range": {
          "low": 0,
          "high": 70
        }
      }
    ]
  }
}
```

### Delete Population

`DELETE /api/populations/:id`

#### Response (HTTP 204)

_empty response_

### Get Filter Builder Counts

`POST /api/filter_builder_counts`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `filters` | string | JSON encoded filter representation |

#### Response (HTTP 200)

```json
{
  "conditions": 61,
  "encounters": 99,
  "patients": 33
}
```

## Risk Assessments

### List Risk Services

`GET /api/risk_services`

#### Response (HTTP 200)

```json
{
  "risk_services": [
    {
      "id": "576c9bcc8bd4d4bdc2ac4316",
      "name": "Catastrophic Health Event"
    },
    {
      "id": "576c9bcf8bd4d4bdc2ac4a1f",
      "name": "Stroke"
    }
  ]
}
```

### List Risk Assessments

`GET /api/patients/:id/risk_assessments`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `risk_service_id` | string | Filter by the risk service ID |
| `start_date` | date | _Optional._ Returns risk assessments that occurred at or after this date |
| `end_date` | date | _Optional._ Returns risk assessments that occurred at or before this date |

#### Response (HTTP 200)

```json
{
  "risk_assessments": [
    {
      "id": "576c9bcf8bd4d4bdc2ac481c",
      "risk_service_id": "576c9bcc8bd4d4bdc2ac429d",
      "date": "2016-01-01",
      "value": 3
    }
  ]
}
```

### List Risk Assessment Events

`GET /api/patients/:id/risk_assessment_events`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `risk_service_id` | string | Filter by the risk assessment group ID |
| `start_date` | date | _Optional._ Returns risk assessments that occured at or after this date |
| `end_date` | date | _Optional._ Returns risk assessments that occured at or before this date |

#### Response

```json
{
  "risk_assessment_events": [
    {
      "id": "576c9bcf8bd4d4bdc2ac481c",
      "risk_service_id": "576c9bcc8bd4d4bdc2ac429d",
      "date": "2016-01-01",
      "value_old": 2,
      "value_new": 3,
      "risk_category": "Clinical Risk"
    }
  ]
}
```

### List Risk Assessment Breakdown

`GET /api/risk_assessments/:id/breakdown`

#### Response (HTTP 200)

```json
{
  "breakdown": {
    "risk_assessment_id": "576c9bcf8bd4d4bdc2ac481c",
    "categories": [
      {
        "name": "Clinical Risk",
        "weight": 25,
        "value": 1,
        "max_value": 4
      },
      {
        "name": "Functional and Environmental Risk",
        "weight": 25,
        "value": 1,
        "max_value": 4
      },
      {
        "name": "Psychosocial and Mental Health Risk",
        "weight": 25,
        "value": 2,
        "max_value": 4
      },
      {
        "name": "Utilization Risk",
        "weight": 25,
        "value": 1,
        "max_value": 4
      }
    ]
  }
}
```

### Bulk Update Risk Assessments

`POST /api/patients/risk_events`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `scores` | string | A JSON array of PatientRisk scores |

PatientRisk

| Name | Type | Description |
|------|------|-------------|
| `patient_id` | string | Patient ID |
| `value` | number | Patient risk score |
| `pie_segments` | array | JSON array of PieSegment objects |
| `datetime` | time | When score was calculated |

PieSegment

| Name | Type | Description |
|------|------|-------------|
| `category` | number | Name of the segment |
| `value` | time | Risk score for this segment |


## Events

### List Events

`GET /api/patients/:id/events`

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `risk_service_id` | string | Required parameter |
| `type` | string | Filters results by event type (medication, condition, encounter, etc) |
| `datetime` | string | Filters results by datetime |

#### Response (HTTP 200)

```json
{
  "event": [
    {
      "id": "576c9bbf8bd4d4bdc2ac4189",
      "type": "medication",
      "datetime": "2015-07-06T00:00:00Z",
      "display_name": "Sorafenib Oral Tablet",
      "old_value": null,
      "new_value": null,
      "created_at": "2017-01-06T00:00:00Z"
    }
  ]
}
```