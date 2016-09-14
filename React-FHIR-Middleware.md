# React-FHIR Middleware

## Populations

#### API
`/Group?actual=false`

#### Structure After Middleware
```
POPULATION: array of objects
├── id: string
├── meta: object
|   └── lastUpdated: string
├── name: string
└── characteristic: array of objects
    ├── code: object
        ├── coding: array of objects
            ├── code: string
            ├── system: string
            └── userSelected: boolean
    ├── exclude: boolean
    ├── valueBoolean: boolean
    └── valueRange: object
        ├── high: object
            └── value: number
        └── low: object
            └── value: number
```

## Huddles

#### API
`/Group?actual=true`

#### Structure After Middleware
```
HUDDLE_GROUP: array of objects
├── id: string
├── name: string
└── dates: array of objects
    ├── datetime: string
    ├── practitioner: string
    └── patients: array of object
        ├── id: string
        └── reason: object
            ├── code: string
            └── text: string
```

## Risk Assessments

#### API
`/RiskAssessment`

#### Structure After Middleware
```
RISK_ASSESSMENT_GROUP: array of objects
├── id: string
├── name: string
└── patients: array of objects
    ├── id: string
    └── risks: array of object
        ├── date: string
        ├── value: number
        └── pie: string
```