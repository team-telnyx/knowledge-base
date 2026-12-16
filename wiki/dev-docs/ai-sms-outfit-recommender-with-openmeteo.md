---
title: AI SMS Outfit Recommender with OpenMeteo
summary: A tutorial for building a Python script that fetches the current weather
  from the OpenMeteo API, generates a friendly outfit recommendation using Telnyx
  Inference (GLM-5.3 Flash), and sends the result as an SMS via Telnyx.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-outfit-recommender
updated_at: 2026-12-15T16:08:30Z
---

# AI SMS Outfit Recommender with OpenMeteo

A tutorial for building a Python script that fetches the current weather from the OpenMeteo API, generates a friendly outfit recommendation using Telnyx Inference (GLM-5.3 Flash), and sends the result as an SMS via Telnyx.

## Overview
This project chains three services to deliver daily weather-based outfit recommendations via SMS:

1. **OpenMeteo API** — retrieves current temperature and weather code (free, no API key required).
2. **Telnyx Inference** — passes the weather data to an LLM to generate a brief, friendly recommendation.
3. **Telnyx SMS** — sends the recommendation as a text message.

![Weather Recommendation Screenshot](/assets/images/telnyx-weather-sms-rec.jpg)

## Checking the weather with OpenMeteo
The free OpenMeteo API returns the current forecast without an API key, though it requires latitude and longitude coordinates. The example uses coordinates 40.7128 (latitude) and -74.0060 (longitude).

```python
def get_weather(latitude, longitude):
    url = f"https://api.open-meteo.com/v1/forecast?latitude={latitude}&longitude={longitude}&current=temperature_2m,weathercode&temperature_unit=fahrenheit&timezone=auto"
    response = requests.get(url)
    data = response.json()

    if response.status_code == 200:
        current = data["current"]
        temperature = current["temperature_2m"]
        weathercode = current["weathercode"]
        weather_description = get_weather_description(weathercode)

        return f"Temperature: {temperature}°F, {weather_description}"
    else:
        return "Failed to fetch weather data"
```

The weather code is mapped to a human-readable string via `get_weather_description`. The mapping covers codes 0–3 (sky conditions), 45–48 (fog), 51–55 (drizzle), 61–67 (rain/snow), 71–77 (snow fall/grains), 80–82 (rain showers), 85–86 (snow showers), and 95–99 (thunderstorms). See the [OpenMeteo weather codes reference](https://open-meteo.com/) for the exhaustive table.

```python
def get_weather_description(code):
    weather_codes = {
        0: "Clear sky", 1: "Mainly clear", 2: "Partly cloudy", 3: "Overcast",
        45: "Fog", 48: "Depositing rime fog",
        51: "Light drizzle", 53: "Moderate drizzle", 55: "Dense drizzle",
        61: "Slight rain", 63: "Moderate rain", 65: "Heavy rain",
        ...
    }
    return weather_codes.get(code, "Unknown")
```

## Generating a recommendation with Telnyx Inference
With the weather string assembled, call Telnyx Inference's chat completions endpoint. The example selects the `zai-org/GLM-5.3-Flash` model, but many state-of-the-art open-source models are available via the [Telnyx LLM Library](https://telnyx.com/products/llm-library). For SDK setup, see the [Inference API Quickstart](Inference API Quickstart).

```python
def get_clothing_recommendation(weather_data):
    url = "https://api.telnyx.com/v2/ai/openai/chat/completions"
    payload = json.dumps(
        {
            "messages": [
                {
                    "role": "system",
                    "content": "You are a helpful assistant that texts me every morning with a brief outfit recommendations based on the weather. Be friendly and brief.",
                },
                {
                    "role": "user",
                    "content": f"The weather today is: {weather_data}. What should I wear?",
                },
            ],
            "model": "zai-org/GLM-5.3-Flash",
            "reasoning_effort": "high",
            "max_tokens": 100,
        }
    )
    headers = {
        "Content-Type": "application/json",
        "Accept": "application/json",
        "Authorization": f"Bearer {os.getenv('TELNYX_API_KEY')}",
    }
    response = requests.post(url, headers=headers, data=payload)
    return response.json()["choices"][0]["message"]["content"]
```

Ensure `TELNYX_API_KEY` is set as an environment variable so it loads via `os.getenv`. The API is also compatible with the OpenAI Python/JS SDKs. A sample output:

> Good morning. Perfect day ahead. Why not try a light, pastel-colored short-sleeved shirt, paired with some beige or light-gray shorts? Add some loafers or sneakers, and you're all set for a sunny day.

## Sending the recommendation via Telnyx SMS
Use the Telnyx Python SDK to send the message. Set `TELNYX_API_KEY` and `TELNYX_PHONE_NUMBER` in your environment, and ensure you have a [Telnyx phone number](https://developers.telnyx.com/docs/messaging/messages/send-message) provisioned for messaging.

```python
import telnyx
telnyx.api_key = os.getenv("TELNYX_API_KEY")

def send_sms(to_number, message):
    return telnyx.Message.create(
        from_=os.getenv("TELNYX_PHONE_NUMBER"),
        to=to_number,
        text=message,
    )
```

## Putting it all together
Chain the three steps: fetch the weather, generate a recommendation, then send the combined text via SMS.

```python
latitude = 40.7128
longitude = -74.0060

weather_description = get_weather(latitude, longitude)
to_number = "+1YOUR_DESTINATION_NUMBER"

recommendation = get_clothing_recommendation(weather_description)
full_text = f"{recommendation}

{weather_description}"

res = send_sms(to_number, full_text)
print("SMS sent!")
```

To run automatically each day, schedule the script with a `cronjob` or your system task scheduler. Possible enhancements include adding humidity to the weather data or personalizing the system prompt with your wardrobe preferences.
