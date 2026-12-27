# Nappi

**A baby sleep monitor that helps parents understand what may have woken their baby up.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?logo=micropython&logoColor=white)

About 20–30% of babies wake up often at night, and most parents can only guess why. A regular baby monitor reports the wake-up itself. Nappi also records the room's temperature, humidity and noise during sleep, looks for what changed before each wake-up, and learns which conditions suit each baby.

This is our final project in Software Engineering at Braude College of Engineering: a working proof of concept that covers the device, the server, the database and the app.

**[Watch the demo videos](https://drive.google.com/drive/folders/1w7cq_y1-RJS_uSfeAakNwZeqerjP_RM0)**

## The app

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/welcome.png" width="170" alt="Welcome screen"><br><b>Welcome</b></td>
    <td align="center" width="25%"><img src="docs/images/home.png" width="170" alt="Home screen with the last nap and the sleep status"><br><b>Last nap</b></td>
    <td align="center" width="25%"><img src="docs/images/best-conditions.png" width="170" alt="Best room conditions for the baby and the current room status"><br><b>Best conditions</b></td>
    <td align="center" width="25%"><img src="docs/images/ai-insights.png" width="170" alt="AI insights with a sleep summary, next sleep and tips"><br><b>AI insights</b></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="docs/images/ai-chat.png" width="170" alt="AI chat answering a question about room temperature"><br><b>AI chat</b></td>
    <td align="center" width="25%"><img src="docs/images/daily-sleep.png" width="170" alt="Bar chart of daily sleep hours"><br><b>Daily sleep</b></td>
    <td align="center" width="25%"><img src="docs/images/sleep-patterns.png" width="170" alt="24-hour clock of usual sleep times"><br><b>Usual sleep times</b></td>
    <td align="center" width="25%"><img src="docs/images/notifications.png" width="170" alt="List of alerts"><br><b>Alerts</b></td>
  </tr>
</table>

The screens show demo data.

## How it works

![System architecture: the device, the backend services, the database and the app](docs/images/architecture.png)

1. **The device notices a change.** A camera on the crib classifies the baby as asleep, awake or not in the crib, and the controller reports each change to the server.
2. **The server collects data.** While the baby sleeps, it reads the temperature, humidity and noise from the device every 5 seconds.
3. **The baby wakes up.** The server compares the readings from the last hour, finds what changed, and asks Google Gemini to explain it in simple words.
4. **The parent gets an alert**, live in the app or as a push notification when the app is closed.
5. **Once a day**, the server summarizes the data and updates the conditions in which this baby sleeps best.

## The logic behind it

| Question | How Nappi answers it |
|---|---|
| **What changed before the wake-up?** | Compares the first and last quarter of the readings from the hour before, and keeps only changes above a set threshold |
| **Which conditions suit this baby?** | Calculates a weighted average of past days: `weight = 1 / (1 + awakenings)`, so calmer days count more |
| **When does the baby usually sleep?** | Sorts sleep sessions by time of day and starts a new group when the gap is over 2 hours |
| **Was it one sleep or several?** | Joins wake-ups less than 30 minutes apart into one sleep, so a short wake-up doesn't count as a new night |
| **When is the next sleep?** | Uses published guidelines for how long a baby can stay awake at each age |

The [backend guide](Code/Backend/README.md#smart-features) explains each one, with examples.

## The device

![The device: open on its arm, closed on its arm, and a closer look inside](docs/images/device.jpg)

- **M5Stack Core2** controller, with a built-in microphone for noise
- **ENV.III** sensor for temperature and humidity
- **M5 UnitV2 AI camera**, running a small image classifier that we trained with Google Teachable Machine

**Privacy:** the camera sends out only the result (asleep, awake or away). The images stay on the camera.

More about the [controller](Code/Monitor/M5Stack%20Core%202/README.md) and the [camera](Code/Monitor/M5%20Unit%20V2%20ML%20AI%20camera/README.md).

## Tech stack

| Part | Technologies |
|---|---|
| **Backend** | Python, FastAPI, SQLAlchemy (async), APScheduler, Server-Sent Events, Web Push |
| **AI** | Google Gemini for insights and chat, TinyML for the camera |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, ECharts |
| **Database** | PostgreSQL |
| **Device** | MicroPython on M5Stack |

## Decisions we changed along the way

- **M5Stack instead of Raspberry Pi.** It was simpler, and its sensors connect without soldering.
- **A trained image classifier instead of eye tracking.** A sleeping baby's eyes are often hidden, and the computer vision libraries were too slow on the device.
- **A web app instead of Flutter.** Parents can open it in any browser, with nothing to install.

## Results

| Test | Target | Result |
|---|---|---|
| AI chat gives a relevant answer about this baby (10 questions, checked by hand) | at least 80% | **90%** |
| An alert reaches the app | up to 2 seconds | **Passed** |
| A statistics chart loads | up to 2 seconds | **Passed** |
| Sensors are read during sleep (device in demo mode) | every 5 seconds | **Passed** |

### Limitations

- We couldn't get a real baby sleep dataset because of privacy rules, so we tested and demonstrated the system with mock data.
- The camera model is a simple proof of concept. It was trained on a small set of images and is less reliable when the lighting changes.
- Nappi offers suggestions, not medical advice.

## Run it locally

You need Python 3.10+, Node.js 20.19+, a PostgreSQL database and a Gemini API key.

> **Note:** the SQL that creates the main tables is not in this repository yet, only the later [migrations](Code/Backend/migrations). The tables are described in the [backend guide](Code/Backend/README.md#database-tables).

**Backend**

```bash
git clone https://github.com/oferElz/Nappi.git
cd Nappi/Code/Backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in this folder, as shown in the [backend guide](Code/Backend/README.md#2-configure-environment), and start the server:

```bash
uvicorn app.main:app --reload --port 8000
```

**Frontend**, in a second terminal

```bash
cd Nappi/Code/Frontend
npm install
npm run dev
```

Open http://localhost:5173.

## What's in this repository

| Folder | Contents |
|---|---|
| [`Code/Backend`](Code/Backend) | Server, sleep analysis, alerts and AI |
| [`Code/Frontend`](Code/Frontend) | The app |
| [`Code/Monitor`](Code/Monitor) | Controller and camera code |
| [`Capstone Project Phase 1`](Capstone%20Project%20Phase%201) | Research and planning |
| [`Capstone Project Phase 2`](Capstone%20Project%20Phase%202) | Project book with the user manual, poster and presentation |

## Team

Ofer Elzara and Oran Efroni

Supervisor: Mr. Uzi Rozen
