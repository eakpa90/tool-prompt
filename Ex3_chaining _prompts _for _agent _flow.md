# Objective: Combine multiple prompts to simulate a tool-using agent.

* Step 1 prompt: Ask for a user’s query (e.g., “What’s the temperature in Paris?”).

User’s query

    What’s the temperature in Instanbul

* Step 2 prompt: Simulate a call to the weather API.

* Prompt

    - Simulate a temperature API response for Instanbul today using this input: {What’s the temperature in Instanbul}.

* Result

{
  "request": {
    "query": "What’s the temperature in Instanbul",
    "normalized_city": "Istanbul"
  },
  "location": {
    "city": "Istanbul",
    "country": "TR",
    "timezone": "Europe/Istanbul",
    "date": "2026-02-24"
  },
  "data": {
    "temperature_c": 11,
    "temperature_f": 51.8,
    "condition": "Partly cloudy"
  },
  "status": {
    "code": 200,
    "message": "success"
  }
}

* Step 3 prompt: Format the final answer back to the user.
Prompt

    “Using the above API response, return a user-friendly sentence summarizing the weather.

* Result

    - The current temperature in Istanbul today is 11 °C, with partly cloudy skies.

* Document the chained process and outputs.

    - Step 1: The process begins by collecting a natural language query from the user, which in this case is “What’s the temperature in Instanbul.” This query serves as the initial input and represents the user’s intent to obtain temperature information for a specific location.

    - Step 2: The query is passed to a simulated temperature API step, where it is interpreted and converted into structured data. During this stage, the system normalizes the city name from “Instanbul” to Istanbul and generates a JSON response containing location details, the current temperature, weather condition, and a success status.

    - Step 3: The structured API response is used in a post-processing step that transforms the machine-readable data into a user-friendly sentence. The output communicates the result clearly by stating that the current temperature in Istanbul today is 11 °C with partly cloudy skies, completing the chained workflow from user query to formatted presentation.

# Comparisons between the chained steps to illustrate improvements or reasoning.

    - The first step captures the user’s intent in natural language but remains unstructured and ambiguous. The second step improves this by converting the query into structured JSON data with normalized location and temperature details, making it machine-readable and reliable for processing. The final step refines the structured data into a clear, user-friendly sentence, improving readability and communication for end users.


