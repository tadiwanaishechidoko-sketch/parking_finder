# Parking Finder

A Python 3.10+ parking-place web application.

## Run on Windows

```powershell
py -3 app.py
```

Then open http://127.0.0.1:8000. The first registered account becomes the administrator.

## Run tests

```powershell
python -m unittest discover -s tests -v
```

## Features

- Account registration and login.
- Parking-space availability and booking.
- A 15-minute payment window, followed by a one-time 5% late increase if unpaid.
- Booking and availability notifications, plus paid-session expiry reminders.
- Browser GPS location sharing with an expiring private link.
- City/town lookup and map support for administrator-mapped spaces.
- English and Russian interface.
- OOP coursework examples covering abstraction, inheritance, encapsulation, and polymorphism.

See the source and `docs/EXPLANATORY_NOTE.md` for implementation details.
