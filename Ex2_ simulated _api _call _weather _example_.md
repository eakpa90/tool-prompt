# Objective: Practice designing prompts that mimic function calls.
## Create a prompt: “Simulate a weather API response for Paris today.

* Input 1

* Prompt 1

    * Simulate a weather API response for Paris today

* Result

{
  "location": "Paris",
  "date": "2026-02-22",
  "weather": {
    "condition": "Partly Cloudy",
    "temperature_celsius": 9,
    "feels_like_celsius": 7,
    "humidity_percent": 68,
    "wind_speed_kph": 14,
    "wind_direction": "NW"
  },
  "forecast": {
    "high_celsius": 11,
    "low_celsius": 4,
    "precipitation_chance_percent": 20
  },
  "status": "success"
}

* Define an expected JSON schema, e.g.:

{
  "location": "Paris",
  "temperature_celsius": 18,
  "condition": "Cloudy"
}

* Prompt 2

    - Simulate a weather API response for Paris today returning result in the json schema below:

{ 
    "location": "Paris", 
    "temperature_celsius": 18, 
    "condition": "Cloudy" 
}

* Result

{
  "location": "Paris",
  "temperature_celsius": 10,
  "condition": "Partly Cloudy"
}

## Test the model with different cities and compare outputs.

* Input 2

* Prompt 1

    - Simulate a weather API response for Zurich today.

* Result

{
  "location": "Zurich",
  "date": "2026-02-22",
  "weather": {
    "condition": "Snow Showers",
    "temperature_celsius": 3,
    "feels_like_celsius": 0,
    "humidity_percent": 82,
    "wind_speed_kph": 18,
    "wind_direction": "N"
  },
  "forecast": {
    "high_celsius": 5,
    "low_celsius": -1,
    "precipitation_chance_percent": 60
  },
  "status": "success"
}

* Prompt 2

    Simulate a weather API response for Zurich today returning result in the json schema below:

{ 
    "location": "Paris", 
    "temperature_celsius": 18, 
    "condition": "Cloudy" 
}

Result

{
  "location": "Zurich",
  "temperature_celsius": 3,
  "condition": "Snow Showers"
}

# Comparing ouputs

    - The output are consistently exhibiting the same behaviour in the sense that when i just ask the model to simulate the weather condition of a place without giving it an actual schema I expect my result to take, it returns the realistic API response but when I define a particular schema for it to follow, it returns exactly what i expect.

# Analysis demonstrating how prompts were refined or how the workflow produced structured results

    - The workflow demonstrates prompt refinement through schema conditioning, where an initial open-ended simulation produced verbose, nested JSON responses, but introducing an explicit output schema in subsequent prompts constrained the model to generate consistent, minimal, and structurally aligned responses across different cities, thereby improving output predictability and format control.

