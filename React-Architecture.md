# React Architecture

## React Components

### Component File Structure

```
app/components/
├── Header
|   ├── Header.js
|   ├── Logo.js
|   ├── Nav.js
|   ├── PageHeader.js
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
|       ├── PatientViewRiskAsterChartPlot.js
|       └── PatientViewRiskAsterChartDetails.js
|   ├── PatientViewTimeline
|       ├── PatientViewTimeline.js
|       └── PatientViewTimelineEvent.js
├── FilterBuilder
|   ├── FilterBuilder.js
|   ├── FilterBuilderCounts.js
|   ├── FilterBuilderType
|       ├── FilterBuilderType.js
|       ├── FilterBuilderTypeItem.js
|   └── FilterBuilderDetails
|       ├── FilterBuilderDetails.js
|       ├── FilterBuilderDetailsPatient.js
|       ├── FilterBuilderDetailsCondition.js
|       └── FilterBuilderDetailsEncounter.js
└── Footer.js
```

### Component Breakdown

#### `Header.js`
![Header](https://s32.postimg.org/84qtfapyt/Screenshot_2016_07_20_12_59_47.png)

#### `PatientList.js`
![PatientList](https://s31.postimg.org/j0n7k424b/Screenshot_2016_07_20_13_21_59.png)

#### `PatientListSelectors.js`
![PatientListSelectors](https://s32.postimg.org/uro2ay3zp/Screenshot_2016_07_20_13_25_29.png)

#### `RiskAssessmentSelector.js`
![RiskAssessmentSelector](https://s32.postimg.org/m2cr6y76t/Screenshot_2016_07_20_13_26_39.png)

#### `FilterSelector.js`
![FilterSelector](https://s32.postimg.org/v3zgy3mp1/Screenshot_2016_07_20_13_28_05.png)

#### `PopulationFilterSelector.js`
![PopulationFilterSelector](https://s31.postimg.org/anpsehhbf/Screenshot_2016_07_20_13_28_57.png)

#### `HuddleFilterSelector.js`
![HuddleFilterSelector](https://s31.postimg.org/x9znh7i5n/Screenshot_2016_07_20_13_29_45.png)

#### `SortBySelector.js`
![SortBySelector](https://s31.postimg.org/5ctpw0ijf/Screenshot_2016_07_20_13_30_42.png)

#### `PatientListResults.js`
![PatientListResults](https://s32.postimg.org/63b0y1at1/Screenshot_2016_07_20_13_31_41.png)

#### `PatientListResultsItem.js`
![PatientListResultsItem](https://s32.postimg.org/cs3o8fy2t/Screenshot_2016_07_20_14_00_59.png)

#### `PatientView.js`
![PatientView](https://s32.postimg.org/f9tuqx6w5/Screenshot_2016_07_20_14_02_56.png)

#### `PatientViewBanner.js`
![PatientViewBanner](https://s31.postimg.org/fu45gzebf/Screenshot_2016_07_20_14_03_53.png)

#### `PatientViewBannerSummary.js`
![PatientViewBannerSummary](https://s32.postimg.org/4wyzv81xh/Screenshot_2016_07_20_14_04_41.png)

#### `PatientViewStats.js`
![PatientViewStats](https://s31.postimg.org/u3og6r9az/Screenshot_2016_07_20_14_06_42.png)

#### `PatientViewStatsRiskAssessment.js`
![PatientViewStatsRiskAssessment](https://s32.postimg.org/e87gwaalh/Screenshot_2016_07_20_14_07_36.png)

#### `PatientViewStatsHuddles.js`
![PatientViewStatsHuddles](https://s32.postimg.org/wfu6a3d51/Screenshot_2016_07_20_14_09_27.png)

#### `PatientViewStatsConditions.js`
![PatientViewStatsConditions](https://s32.postimg.org/ruxv6fuwl/Screenshot_2016_07_20_14_10_50.png)

#### `PatientViewStatsMedications.js`
![PatientViewStatsMedications](https://s32.postimg.org/plp040nyd/Screenshot_2016_07_20_14_11_01.png)

#### `PatientViewRiskAsterChart.js`
![PatientViewRiskAsterChart](https://s31.postimg.org/8wy14r4hj/Screenshot_2016_07_20_14_12_38.png)

#### `PatientViewRiskAsterChartPlot.js`
![PatientViewRiskAsterChartPlot](https://s31.postimg.org/4cbuptks7/Screenshot_2016_07_20_14_12_49.png)

#### `PatientViewRiskAsterChartDetails.js`
![PatientViewRiskAsterChartDetails](https://s31.postimg.org/pn9eu32wn/Screenshot_2016_07_20_14_12_55.png)

#### `PatientViewTimeline.js`
![PatientViewTimeline](https://s32.postimg.org/8ysjv6875/Screenshot_2016_07_20_14_16_11.png)

#### `PatientViewTimelineItem.js`
![PatientViewTimelineItem](https://s32.postimg.org/voroo5rep/Screenshot_2016_07_20_14_16_36.png)

#### `FilterBuilder.js`
![FilterBuilder](https://s32.postimg.org/gpsi6e8md/Screenshot_2016_07_20_14_21_23.png)

#### `FilterBuilderCounts.js`
![FilterBuilderCounts](https://s31.postimg.org/gm5wdiknv/Screenshot_2016_07_20_14_23_29.png)

#### `FilterBuilderType.js`
![FilterBuilderType](https://s31.postimg.org/6d7g7xv0r/Screenshot_2016_07_20_14_24_17.png)

#### `FilterBuilderTypeItem.js`
![FilterBuilderTypeItem](https://s31.postimg.org/n7qfibnij/Screenshot_2016_07_20_14_27_48.png)

#### `FilterBuilderDetails.js`
![FilterBuilderDetails](https://s32.postimg.org/3r3edy1zp/Screenshot_2016_07_20_14_28_37.png)

#### `FilterBuilderDetailsPatient.js`
![FilterBuilderDetailsPatient](https://s31.postimg.org/jmn9119zr/Screenshot_2016_07_20_14_30_12.png =500x)

#### `FilterBuilderDetailsCondition.js`
![FilterBuilderDetailsCondition](https://s31.postimg.org/5hhfz80yf/Screenshot_2016_07_20_14_31_31.png =500x)

#### `FilterBuilderDetailsEncounter.js`
![FilterBuilderDetailsEncounter](https://s31.postimg.org/c97v22pxz/Screenshot_2016_07_20_14_31_41.png =500x)

#### `Footer.js`
![Footer](https://s31.postimg.org/m47osozqz/Screenshot_2016_07_20_14_34_44.png)