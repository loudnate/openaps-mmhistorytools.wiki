The best source of examples are the [unit test cases](https://github.com/loudnate/openaps-mmhistorytools/tree/master/tests).

Here's the output from running the following commands on the [temp_basal_suspend.json](https://github.com/loudnate/openaps-mmhistorytools/blob/master/tests/fixtures/temp_basal_suspend.json) fixture:

`$ openaps use mmhistorytools clean temp_basal_suspend.json --start 2015-06-13T11:37:58 | openaps use mmhistorytools reconcile | openaps use mmhistorytools resolve --now 2015-06-13T15:37:58 | openaps use mmhistorytools normalize --basal-profile basal.json --zero-at 2015-06-13T15:37:58`
```json
[
  {
    "start_at": -23, 
    "description": "Normal bolus: 3.0U", 
    "end_at": -23, 
    "amount": 3.0, 
    "type": "Bolus", 
    "unit": "U"
  }, 
  {
    "start_at": -23, 
    "description": "BolusWizard", 
    "end_at": -23, 
    "amount": 38, 
    "type": "Meal", 
    "unit": "g"
  }, 
  {
    "amount": 0.15999999999999992, 
    "start_at": -38, 
    "description": "TempBasal 120 percent", 
    "type": "TempBasal", 
    "unit": "U/hour", 
    "end_at": -1
  }, 
  {
    "amount": -0.8, 
    "start_at": -38, 
    "description": "Pump Suspend", 
    "type": "TempBasal", 
    "unit": "U/hour", 
    "end_at": -38
  }, 
  {
    "amount": -0.75, 
    "start_at": -44, 
    "description": "Pump Suspend", 
    "type": "TempBasal", 
    "unit": "U/hour", 
    "end_at": -38
  }, 
  {
    "amount": 0.15000000000000002, 
    "start_at": -60, 
    "description": "TempBasal 120 percent", 
    "type": "TempBasal", 
    "unit": "U/hour", 
    "end_at": -44
  }, 
  {
    "start_at": -118, 
    "description": "Normal bolus: 1.4U", 
    "end_at": -118, 
    "amount": 1.4, 
    "type": "Bolus", 
    "unit": "U"
  }, 
  {
    "start_at": -149, 
    "description": "Normal bolus: 4.0U", 
    "end_at": -149, 
    "amount": 3.55, 
    "type": "Bolus", 
    "unit": "U"
  }
]
```