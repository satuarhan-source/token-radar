# Idaho Hospitals: type, ownership, emergency services and overall star rating

Source: CMS Provider Data (data.cms.gov), dataset xubh-q36u (Hospital General Information), no key. All values below are quoted exactly as the source returns them; figures 2 decimals (half away from zero) computed from unrounded values.

## Raw count excerpt

Response pretty-printed; the `count` field is the raw count the request returned:

```json
{
  "count": 49,
  "results": [
    {
      "facility_id": "130002",
      "facility_name": "ST LUKES MAGIC VALLEY MEDICAL CENTER",
      "address": "801 POLE LINE ROAD WEST",
      "citytown": "TWIN FALLS",
      "state": "ID",
      "zip_code": "83301",
      "countyparish": "TWIN FALLS",
      "telephone_number": "(208) 814-1000",
      "hospital_type": "Acute Care Hospitals",
      "hospital_ownership": "Voluntary non-profit - Private",
      "emergency_services": "Yes",
      "meets_criteria_for_birthing_friendly_designation": "Y",
      "hospital_overall_rating": "4",
      "hospital_overall_rating_footnote": "",
      "mort_group_measure_count": "8",
      "count_of_facility_mort_measures": "7",
      "count_of_mort_measures_better": "0",
      "count_of_mort_measures_no_different": "7",
      "count_of_mort_measures_worse": "0",
      "mort_group_footnote": "",
      "safety_group_measure_count": "8",
      "count_of_facility_safety_measures": "6",
      "count_of_safety_measures_better": "1",
      "count_of_safety_measures_no_different": "5",
      "count_of_safety_measures_worse": "0",
      "safety_group_footnote": "",
      "readm_group_measure_count": "11",
      "count_of_facility_readm_measures": "7",
      "count_of_readm_measures_better": "2",
      "count_of_readm_measures_no_different": "5",
      "count_of_readm_measures_worse": "0",
      "readm_group_footnote": "",
      "pt_exp_group_measure_count": "15",
      "count_of_facility_pt_exp_measures": "15",
      "pt_exp_group_footnote": "",
      "te_group_measure_count": "10",
      "count_of_facility_te_measures": "10",
      "te_group_footnote": ""
    }
  ]
}
```

## PROOF

- Request 1: GET https://data.cms.gov/provider-data/api/1/datastore/query/xubh-q36u/0?conditions[0][property]=state&conditions[0][value]=ID&limit=500 | 2026-12-01T19:32:46Z | HTTP 200
- First response's Date header line, copied exactly: `date: Tue, 01 Dec 2026 19:32:46 GMT`

## Hospital table (all 49 hospitals returned, sorted by facility_id)

| facility_id | facility_name | citytown | hospital_type | hospital_ownership | emergency_services | hospital_overall_rating |
|---|---|---|---|---|---|---|
| 130002 | ST LUKES MAGIC VALLEY MEDICAL CENTER | TWIN FALLS | Acute Care Hospitals | Voluntary non-profit - Private | Yes | 4 |
| 130003 | ST JOSEPH REGIONAL MEDICAL CENTER | LEWISTON | Acute Care Hospitals | Voluntary non-profit - Private | Yes | 2 |
| 130006 | ST LUKE'S REGIONAL MEDICAL CENTER | BOISE | Acute Care Hospitals | Voluntary non-profit - Private | Yes | 5 |
| 130007 | SAINT ALPHONSUS REGIONAL MEDICAL CENTER | BOISE | Acute Care Hospitals | Voluntary non-profit - Church | Yes | 3 |
| 130013 | SAINT ALPHONSUS MEDICAL CENTER - NAMPA | NAMPA | Acute Care Hospitals | Voluntary non-profit - Church | Yes | 3 |
| 130014 | WEST VALLEY MEDICAL CENTER | CALDWELL | Acute Care Hospitals | Proprietary | Yes | 5 |
| 130018 | EASTERN IDAHO REGIONAL MEDICAL CENTER | IDAHO FALLS | Acute Care Hospitals | Proprietary | Yes | 3 |
| 130025 | MADISON MEMORIAL HOSPITAL | REXBURG | Acute Care Hospitals | Government - Local | Yes | Not Available |
| 130028 | PORTNEUF MEDICAL CENTER | POCATELLO | Acute Care Hospitals | Proprietary | Yes | 4 |
| 13003F | BOISE VA MEDICAL CENTER | BOISE | Acute Care - Veterans Administration | Veterans Health Administration | Yes | 5 |
| 130049 | KOOTENAI HEALTH | COEUR D'ALENE | Acute Care Hospitals | Government - Hospital District or Authority | Yes | 4 |
| 130063 | TREASURE VALLEY HOSPITAL | BOISE | Acute Care Hospitals | Proprietary | No | Not Available |
| 130065 | MOUNTAIN VIEW HOSPITAL | IDAHO FALLS | Acute Care Hospitals | Physician | Yes | 3 |
| 130066 | NORTHWEST SPECIALTY HOSPITAL | POST FALLS | Acute Care Hospitals | Proprietary | No | Not Available |
| 130071 | ST LUKE'S NAMPA MEDICAL CENTER | NAMPA | Acute Care Hospitals | Voluntary non-profit - Private | Yes | 5 |
| 130073 | GROVE CREEK MEDICAL CENTER | BLACKFOOT | Acute Care Hospitals | Voluntary non-profit - Private | No | Not Available |
| 130074 | IDAHO FALLS COMMUNITY HOSPITAL, LLC | IDAHO FALLS | Acute Care Hospitals | Proprietary | Yes | 4 |
| 130779 | CASCADE MEDICAL CENTER | CASCADE | Rural Emergency Hospital | Government - Hospital District or Authority | Yes | Not Available |
| 131301 | BOUNDARY COMMUNITY HOSPITAL | BONNERS FERRY | Critical Access Hospitals | Voluntary non-profit - Other | Yes | Not Available |
| 131302 | NORTH CANYON MEDICAL CENTER | GOODING | Critical Access Hospitals | Voluntary non-profit - Private | No | Not Available |
| 131303 | NELL J REDFIELD MEMORIAL HOSPITAL | MALAD CITY | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131304 | POWER COUNTY HOSPITAL DISTRICT | AMERICAN FALLS | Critical Access Hospitals | Government - Hospital District or Authority | Yes | Not Available |
| 131305 | STEELE MEMORIAL MEDICAL CENTER | SALMON | Critical Access Hospitals | Government - Local | Yes | 3 |
| 131307 | WEISER MEMORIAL HOSPITAL | WEISER | Critical Access Hospitals | Government - Hospital District or Authority | Yes | Not Available |
| 131309 | CARIBOU MEDICAL CENTER | SODA SPRINGS | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131310 | ST LUKE'S JEROME | JEROME | Critical Access Hospitals | Voluntary non-profit - Private | Yes | Not Available |
| 131311 | ST LUKE'S ELMORE MEDICAL CENTER | MOUNTAIN HOME | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 5 |
| 131312 | ST LUKE'S MCCALL | MCCALL | Critical Access Hospitals | Proprietary | Yes | Not Available |
| 131313 | TETON VALLEY HOSPITAL | DRIGGS | Critical Access Hospitals | Voluntary non-profit - Private | Yes | Not Available |
| 131314 | SHOSHONE MEDICAL CENTER | KELLOGG | Critical Access Hospitals | Government - Hospital District or Authority | Yes | 3 |
| 131315 | SYRINGA GENERAL HOSPITAL | GRANGEVILLE | Critical Access Hospitals | Voluntary non-profit - Private | Yes | Not Available |
| 131316 | BEAR LAKE MEMORIAL HOSPITAL | MONTPELIER | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131317 | BENEWAH COMMUNITY HOSPITAL | SAINT MARIES | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131318 | VALOR HEALTH | EMMETT | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131319 | MINIDOKA MEMORIAL HOSPITAL | RUPERT | Critical Access Hospitals | Government - Local | Yes | Not Available |
| 131320 | CLEARWATER VALLEY HOSPITAL & CLINICS | OROFINO | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 2 |
| 131321 | ST MARY'S HOSPITAL | COTTONWOOD | Critical Access Hospitals | Voluntary non-profit - Private | Yes | Not Available |
| 131322 | FRANKLIN COUNTY MEDICAL CENTER | PRESTON | Critical Access Hospitals | Voluntary non-profit - Other | Yes | 3 |
| 131323 | ST LUKE'S WOOD RIVER MEDICAL CENTER | KETCHUM | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 4 |
| 131324 | LOST RIVERS MEDICAL CENTER | ARCO | Critical Access Hospitals | Government - Hospital District or Authority | Yes | Not Available |
| 131325 | BINGHAM MEMORIAL HOSPITAL | BLACKFOOT | Critical Access Hospitals | Voluntary non-profit - Private | Yes | Not Available |
| 131326 | CASSIA REGIONAL HOSPITAL | BURLEY | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 3 |
| 131327 | GRITMAN MEDICAL CENTER | MOSCOW | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 3 |
| 131328 | BONNER GENERAL HOSPITAL | SANDPOINT | Critical Access Hospitals | Voluntary non-profit - Private | Yes | 2 |
| 134002 | INTERMOUNTAIN HOSPITAL | BOISE | Psychiatric | Proprietary | No | Not Available |
| 134009 | LIFEWAYS HOSPITAL | BOISE | Psychiatric | Voluntary non-profit - Private | No | Not Available |
| 134010 | STATE HOSPITAL SOUTH | BLACKFOOT | Psychiatric | Government - State | No | Not Available |
| 134017 | COTTONWOOD CREEK BEHAVIORAL HOSPITAL | MERIDIAN | Psychiatric | Proprietary | No | Not Available |
| 134019 | STATE HOSPITAL NORTH | OROFINO | Psychiatric | Government - State | No | Not Available |

## Tallies (from the 49 hospitals above)

### Hospitals per hospital_type
| hospital_type | hospitals |
|---|---|
| Critical Access Hospitals | 26 |
| Acute Care Hospitals | 16 |
| Psychiatric | 5 |
| Acute Care - Veterans Administration | 1 |
| Rural Emergency Hospital | 1 |

### Hospitals per hospital_ownership
| hospital_ownership | hospitals |
|---|---|
| Voluntary non-profit - Private | 18 |
| Proprietary | 9 |
| Government - Local | 8 |
| Government - Hospital District or Authority | 6 |
| Voluntary non-profit - Church | 2 |
| Voluntary non-profit - Other | 2 |
| Government - State | 2 |
| Veterans Health Administration | 1 |
| Physician | 1 |

### With emergency_services = Yes
| emergency_services | hospitals |
|---|---|
| Yes | 40 |
| No | 9 |

### Per hospital_overall_rating value (not a number: not rated)
| hospital_overall_rating | hospitals |
|---|---|
| 1 | 0 |
| 2 | 3 |
| 3 | 9 |
| 4 | 5 |
| 5 | 5 |
| Not Available | 27 |

Rated hospitals: **22**. Average rating of rated hospitals: **3.55** (from unrounded values, half away from zero).

## D2

`id-hospitals.csv` — one row per hospital returned, sorted by facility_id, columns in the listed order, values as returned. Attached under Rule 25 as a data file.
