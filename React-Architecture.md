# React Architecture

## React Components

### Structure

```
app/components/
├── Header.js
├── PatientList
|   ├── PatientList.js
|   ├── PatientListSelectors
|       ├── PatientListSelectors.js
|       ├── RiskAssessmentSelector.js
|       ├── FilterSelector
|           ├── FilterSelector.js
|           ├── PopulationFilterSelector.js
|           └── HuddleFilterSelector.js
|       └── SortBySelector.js
|   └── PatientListResults
|       ├── PatientListResults.js
|       └── PatientListResultsItem.js
├── PatientView
|   ├── PatientView.js
|   ├── PatientViewBanner
|       ├── PatientViewBanner.js
|       ├── PatientViewBannerSummary.js
|       └── PatientViewBannerRiskHistoryChart.js
|   ├── PatientViewStats
|       ├── PatientViewStats.js
|       ├── PatientViewStatsRiskAssessment.js
|       ├── PatientViewStatsHuddles.js
|       ├── PatientViewStatsConditions.js
|       └── PatientViewStatsMedications.js
|   ├── PatientViewRiskAsterChart
|       ├── PatientViewRiskAsterChart.js
|       └── PatientViewRiskAsterChartDetails.js
|   ├── PatientViewTimeline
|       ├── PatientViewTimeline.js
|       └── PatientViewTimelineItem.js
├── FilterBuilder
|   ├── FilterBuilder.js
|   ├── FilterBuilderHeader
|       ├── FilterBuilderHeader.js
|       └── FilterBuilderHeaderCounts.js
|   ├── FilterBuilderType
|       ├── FilterBuilderType.js
|       └── FilterBuilderTypeItem
|           ├── FilterBuilderTypeItem.js
|           ├── FilterBuilderTypePatient.js
|           ├── FilterBuilderTypeCondition.js
|           └── FilterBuilderTypeEncounter.js
|   └── FilterBuilderDetails
|       ├── FilterBuilderDetails.js
|       ├── FilterBuilderDetailsItem
|           ├── FilterBuilderDetailsItem.js
|           ├── FilterBuilderDetailsPatient.js
|           ├── FilterBuilderDetailsCondition.js
|           └── FilterBuilderDetailsEncounter.js
|       └── FilterBuilderDetailsSave.js
└── Footer.js
```