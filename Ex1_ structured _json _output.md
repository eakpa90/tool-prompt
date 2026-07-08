# Objective: Create prompts that produce structured machine-readable output.

## Write a prompt that asks for unstructured information (e.g., “List three cities with their populations.”).

* Input 1

* Prompt 1

    - List four cities with their populations

* Result

* Here’s a list of four cities with approximate populations:

    Tokyo – ~37 million
    New York City – ~8.5 million
    Paris – ~2.1 million
    Sydney – ~5.3 million

## Rewrite the prompt to enforce structured JSON output:

      - Example: “Return the following in JSON format: [{city: - - string, population: number}].”

* Prompt 2

    - Returning the answer in JSON format: [{city: string, - - - - population: number}], List four cities with their populations

* Result

[
  {
    "city": "Tokyo",
    "population": 37000000
  },
  {
    "city": "New York City",
    "population": 8500000
  },
  {
    "city": "Paris",
    "population": 2100000
  },
  {
    "city": "Sydney",
    "population": 5300000
  }
]

# Test with multiple inputs and verify the JSON stays valid.

* Input 2

* Prompt 1

    - List three countries and their respective GDPs in USD

* Result

- Here’s a simple list of three countries with their approximate nominal GDPs in USD:

    - United States – $30.62 trillion USD
    - China – $19.40 trillion USD
    - Nigeria – $285 billion USD

* Prompt 2

    - Returning the answer in JSON format: [{Country: string, GDP: number}], List three countries and their respective GDPs in USD

* Result

[
  {
    "country": "United States",
    "gdp_usd": 30615000000000
  },
  {
    "country": "China",
    "gdp_usd": 19398577000000
  },
  {
    "country": "Nigeria",
    "gdp_usd": 285000000000
  }
]

# Analysis demonstrating how prompts were refined or how the workflow produced structured results

    - For the second input, at first, the prompt “List 3 countries and their GDP” was open-ended and could produce unstructured text with inconsistent formats or outdated numbers. By refining it to “List 3 countries and their nominal GDP in USD, and return the answer in JSON format [{country: string, gdp_usd: number}]”, the output became structured, machine-readable, and consistently formatted. This refinement added clarity about the output type, units, and format, enabling precise, repeatable results suitable for programming or data processing. Essentially, the workflow demonstrates how moving from ambiguous instructions to specific, structured prompts produces reliable and well-organized data. This is the same thing or scenario in the first output as well.

# Comparisons between weak vs revised prompts and JSON validation to illustrate improvements or reasoning.

    - Weak prompts like “List 3 countries and their GDP” or “List four cities with their populations”, often produce inconsistent, unstructured, or hard-to-parse text. Revised prompts that specify JSON output with clear keys and units enforce consistency, readability, and predictable formatting. Chaining steps, such as first selecting reliable data and then formatting it into a structured array, further improves accuracy and usability, producing clean, machine-readable results suitable for programming
