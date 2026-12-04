# ARDF JSON Format version 1.1b

The ARDF JSON format is a lightweight way to exchange ARDF (Radio Orienteering) competition data in web apps, APIs and small tools.

Current version: **ARDF JSON is in develop. It can be changed!**

The exact structure and allowed values are defined in the JSON Schema.

## Schema & examples in this repository

In this repository you will find:

- **JSON Schema for ARDF JSON**  
  Defines all properties, data types, enums and time formats.

- **Example JSON files**  
  Demonstrating a complete event document plus smaller race, results and startlist fragments.
  `ardf_schema_example.json` is the full document example for the schema. The other example
  files show reusable fragments that can be embedded in or derived from a full ARDF JSON
  document.

## Orienteering course visits

For an `ORIENTEERING` race, each entry in `category_control_points` is one visit in course order. Repeating an SI code means the competitor must visit that station again. Set the optional Boolean `random_order` to `true` on consecutive visits that may be completed in any order within their group. A missing or false flag ends the group. This maps to the IOF XML 3.0 `CourseControl` attribute `randomOrder`. Other race types retain their existing visit rules.

For example, the following course requires station 31 first, stations 42 and 53 in either order, and station 31 again to complete the course.

```json
[
  {"si_code": 31, "control_type": "CONTROL"},
  {"si_code": 42, "control_type": "CONTROL", "random_order": true},
  {"si_code": 53, "control_type": "CONTROL", "random_order": true},
  {"si_code": 31, "control_type": "CONTROL"}
]
```
