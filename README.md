# Restaurant Insights Agent

This project provides a lightweight agent capable of returning restaurant-related insights using several tools. The agent can fetch restaurant reviews, sanitation reports, locations, and weather information for a given city.

## Features

### 1. **Restaurant Reviews**

Reads data from a local Parquet file and returns a list of restaurant reviews.

### 2. **Sanitation Reports**

Loads sanitation inspection results from a Parquet file and exposes them through a tool.

### 3. **Restaurant Locations**

Returns predefined restaurant-to-city mappings.

### 4. **Weather Information**

Fetches real-time weather using OpenStreetMap's Nominatim API for geocoding and Open-Meteo for weather data.

## Project Structure

* Parquet files should be located in a directory named `parquets` one level above the current working directory.
* Tools are defined as Python functions and registered to the agent.

## Agent Description

The agent uses a lightweight LLM model (`gpt-4o-mini`) and enforces clear, concise responses. It automatically invokes tools when users request data.

## Running the Agent

Integrate or call the agent within your framework by registering the provided functions as tools.

```bash
cd agent_examples
adk web --host 127.0.0.1 --port 5000
```

## Notes

* External API calls (Nominatim, Open-Meteo) require internet access.
* Nominatim imposes strict rate limits; consider caching results if running at scale.
