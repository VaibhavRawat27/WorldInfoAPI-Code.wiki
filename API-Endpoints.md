# 📌 API Endpoints

## ✅ 1. `/time`

Returns **all real-time information** about the given country or timezone.

### Parameters:

| Name       | Type   | Required | Example             |
|------------|--------|----------|---------------------|
| `country`  | string | optional | `?country=India`    |
| `timezone` | string | optional | `?timezone=Asia/Kolkata` |

---

### Sample Response

```json
{
  "country": "India",
  "flag_image": "https://flagcdn.com/w320/in.png",
  "time": "20:11:25",
  "date": "2025-07-17",
  "weather": {
    "temperature": "27.7°C",
    "condition": "Overcast Clouds"
  },
  "nasa_image": {
    "title": "3I/ATLAS",
    "image_url": "https://apod.nasa.gov/apod/image/2507/noirlab2522a_3i1056.jpg"
  }
}

## ✅ 2. `/compare`
Compare time between two timezones.

/compare?from=Asia/Kolkata&to=America/New_York

Sample Resource 
{
  "from": "Asia/Kolkata",
  "to": "America/New_York",
  "time_now_from": "20:11:25",
  "time_now_to": "10:41:25",
  "difference_hours": 9.5
}
