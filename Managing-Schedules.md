# Table Of Contents
- [Overview](#overview)
- [Creating A Schedule](#creating-a-schedule)
  - [Set Up](#set-up)
    - [Schedule Name](#schedule-name)
    - [Info](#info)
    - [Schedule](#schedule)
- [Adding A Schedule To The Week](#adding-a-schedule-to-the-week)
- [Example Schedule](#example-schedule)

# Overview
Schedules are created by adding them to the schedules.json file

The .json file is the loaded into the timeMonitor.js file using the readOnlineFile function from ScriptPlus.js

In the timeMonitor.js file, the variable schedulesPerWeek is an object which has the schedule planned for each day.

# Creating A Schedule
Each new schedule has three parts
1. The name of the schedule
2. Some info about that schedule
3. An array holding the data for each period

## Set Up
Here is the format for a new schedule:
```json
{
  "schedule_name":{
    "info":{

    },
    "schedule":[

    ]
  }
}
```
### Schedule Name
You can choose to name schedule_name to whatever name you feel like. This will be referenced later to [add the schedule to the week].

**:warning: Important!** Each schedule name must be unique. Having multiple schedules with the same name will result in unknown outcomes when that schedule is picked to track for the day.

### Info
Two things are required to add to the info object:
1. schoolStartTime (hour and minute)
2. schoolEndTime (hour and minute)

The info object will look like this when complete:
```json
"info":{
  "schoolStartTime":{
    "hour":7,
    "minute":35
  },
  "schoolEndTime":{
    "hour":14,
    "minute":35
  }
},
```
**:warning: Important!** The hour must be in the 24-hour time format

Notice that "schoolStartTime" and "schoolEndTime" both require "hour" and "minute". "schoolStartTime" must also be a time value that is larger than "schoolEndTime".

### Schedule
"schedule" is an array holding each period for the day. Each period entered into the array must be in the order that they will be for the day.

For example, if you had periods 1, 2, and 3, then they need to be listed in the array as 1, 2, 3 and not 2, 1, 3.

An example of one period in the schedule is listed below:
```json
"schedule":[
  {
    "periodName":"example_period",
    "startTime":{
      "hour":7,
      "minute":35
    },
    "endTime":{
      "hour":8,
      "minute":15
    }
  }
]
```
"periodName" is a String that holds that value of the name of the period.

"startTime" is an object that holds the values "hour" and "minute" of the start of the period.

"endTime" is an object that holds the values "hour" and "minute" of the end of the period.

# Adding A Schedule To The Week

In the timeMonitor.js file, there is a variable named "schedulesPerWeek"
```javascript
const schedulesPerWeek = {
  "Sunday":false,
  "Monday":"schedule_name",
  "Tuesday":"schedule_name",
  "Wednesday":"schedule_name",
  "Thursday":"schedule_name",
  "Friday":"schedule_name",
  "Saturday":false
};
```
If you do not want a schedule for a day, set that days value to false. Otherwise, set the days value to the name of your scedule.

# Example Schedule

Here is an example of the schedules.js to copy and edit:
```json
{
  "schedule_name":{
    "info":{
      "schoolStartTime":{
        "hour":7,
        "minute":35
      },
      "schoolEndTime":{
        "hour":14,
        "minute":55
      }
    },
    "schedule":[
      {
        "periodName":"Period 1",
        "startTime":{
          "hour":7,
          "minute":35
        },
        "endTime":{
          "hour":8,
          "minute":27
        }
      },
      {
        "periodName":"Passing Period",
        "startTime":{
          "hour":8,
          "minute":27
        },
        "endTime":{
          "hour":8,
          "minute":34
        }
      },
      {
        "periodName":"Period 2",
        "startTime":{
          "hour":8,
          "minute":34
        },
        "endTime":{
          "hour":9,
          "minute":26
        }
      },
      {
        "periodName":"Passing Period",
        "startTime":{
          "hour":9,
          "minute":26
        },
        "endTime":{
          "hour":9,
          "minute":33
        }
      },
      {
        "periodName":"Period 3",
        "startTime":{
          "hour":9,
          "minute":33
        },
        "endTime":{
          "hour":10,
          "minute":25
        }
      },
      {
        "periodName":"Passing Period",
        "startTime":{
          "hour":10,
          "minute":25
        },
        "endTime":{
          "hour":10,
          "minute":32
        }
      },
      {
        "periodName":"Period 4",
        "startTime":{
          "hour":10,
          "minute":32
        },
        "endTime":{
          "hour":11,
          "minute":24
        }
      },
      {
        "periodName":"A Lunch",
        "startTime":{
          "hour":11,
          "minute":24
        },
        "endTime":{
          "hour":11,
          "minute":54
        }
      },
      {
        "periodName":"B Lunch",
        "startTime":{
          "hour":11,
          "minute":54
        },
        "endTime":{
          "hour":12,
          "minute":24
        }
      },
      {
        "periodName":"C Lunch",
        "startTime":{
          "hour":12,
          "minute":24
        },
        "endTime":{
          "hour":12,
          "minute":54
        }
      },
      {
        "periodName":"Passing Period",
        "startTime":{
          "hour":12,
          "minute":54
        },
        "endTime":{
          "hour":13,
          "minute":1
        }
      },
      {
        "periodName":"Period 6",
        "startTime":{
          "hour":13,
          "minute":1
        },
        "endTime":{
          "hour":13,
          "minute":56
        }
      },
      {
        "periodName":"Passing Period",
        "startTime":{
          "hour":13,
          "minute":56
        },
        "endTime":{
          "hour":14,
          "minute":3
        }
      },
      {
        "periodName":"Period 7",
        "startTime":{
          "hour":14,
          "minute":3
        },
        "endTime":{
          "hour":14,
          "minute":55
        }
      }
    ]
  }
}
```