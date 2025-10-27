# LineLink – Real-Time Power Line Risk Monitoring

LineLink is a full-stack web application built during a hackathon that monitors high-voltage transmission lines and predicts risk levels based on environmental conditions. The goal was to help utility operators detect potential overheating or failure risk early so they can take preventative action.

---

## What the App Does

- Displays power lines on an interactive map
- Pulls live weather data based on each line’s location
- Uses an IEEE-738-based thermal estimation to approximate conductor temperature
- Assigns a risk level (Low / Moderate / High / Critical)
- Sends automatic SMS alerts using Twilio when the risk gets too high
- Updates results in real time through a React dashboard

---

## My Role (Solo/Team Contribution)

I developed the entire frontend in React, built the backend using Flask, implemented the thermal estimation logic, integrated OpenWeather for live weather data, and set up Twilio for automated SMS alerts.

---

## Tech Stack

| Area          | Tools                            |
| ------------- | -------------------------------- |
| Frontend      | React, Leaflet.js (map), Axios   |
| Backend       | Python (Flask)                   |
| Weather Data  | OpenWeather API                  |
| Thermal Model | IEEE-738 equation implementation |
| Notifications | Twilio SMS                       |
| Visualization | Dynamic UI indicators in React   |

---

## How It Works (In Simple Terms)

1. The user selects a line on the map.
2. The backend fetches current weather conditions.
3. A simplified version of the IEEE-738 thermal model is used to estimate conductor temperature.
4. A risk score is assigned.
5. If the score passes a threshold, an SMS warning is sent out.

---

---

## Why This Was Built

During the hackathon, our challenge was to create something with real-world impact. Power line failure is a serious issue, especially during extreme weather. We wanted to build a quick, visual tool that could help operators respond before a failure happens.

---

## Possible Next Steps

- Historical temperature + risk trend graphs
- Additional risk factors (icing, conductor sag)
- Multi-user dashboard with logins
- Predictive modeling using ML

---

## Screenshots (To Be Added)

- Dashboard overview
- Map view with risk markers
- Line detail panel
- Alert example

---
