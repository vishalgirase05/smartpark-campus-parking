# SmartPark: College Campus Parking System

### [▶ Live demo: open SmartPark in your browser](https://vishalgirase05.github.io/smartpark-campus-parking/)

SmartPark is a browser-based smart parking simulation for our college campus. It shows the real campus layout with 91 parking slots, lets you book a slot, gives you a receipt, and draws an animated route from the entry gate to your slot.

It is a single HTML file with no server or install. Try the [live demo](https://vishalgirase05.github.io/smartpark-campus-parking/), or open `index.html` in any browser.



![SmartPark main screen](screenshots/dashboard.png)

## Campus layout

The map mirrors the actual parking layout of the college:

| Zone | Slots | Location |
|---|---|---|
| E Zone | E1 – E40 | Left road, beside the Ground. The entry gate is between E12 and E13. |
| W Zone | W1 – W37 | Right road, beside the Ground |
| G Zone | G1 – G14 | Near the Engineering Campus |

The map also shows these landmarks: the Engineering Campus, the Ground (college playground), the Girls' Hostel, the Workshop and the Pharmacy.

## Features

**Booking**
- Click any green slot to book it with your name, vehicle number and duration (30 min to 12 hrs)
- Car (₹20/hr) or bike (₹10/hr) pricing
- Checks the vehicle number format (for example `MH 15 AB 1234` or `22 BH 1234 AA`) and stops the same vehicle being parked twice
- **Nearest free slot** button that finds the closest free slot to the entry gate by road distance
- Live countdown on every booking, a warning when less than 5 minutes are left, and automatic release when the time runs out
- Extend a booking by 30 minutes or 1 hour

**Receipt and navigation**
- A receipt and entry pass with a scannable Code 128 barcode of the booking ID
- Print the receipt or save it as a PDF, or copy it as text
- Turn-by-turn navigation with an animated route that follows the campus roads

**Monitoring**
- Live occupancy bars for each zone and today's earnings
- Admin dashboard with occupancy, earnings, bookings per hour, active bookings and booking history
- Export all bookings as CSV
- Search by name, vehicle number or slot
- Hover over a slot to see who parked there and when the booking ends

**Interface**
- Light and dark themes
- Map zoom controls
- Works on phones, where pop-ups slide up from the bottom of the screen

| Navigation | Receipt |
|---|---|
| ![Navigation](screenshots/navigation.png) | ![Receipt](screenshots/receipt.png) |

| Admin dashboard | Dark mode |
|---|---|
| ![Admin dashboard](screenshots/admin.png) | ![Dark mode](screenshots/dark-mode.png) |

<p align="center"><img src="screenshots/mobile.png" width="300" alt="Mobile view"/></p>

## Run it

1. Download or clone this repository.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.

Bookings are saved in your browser's local storage, so they are still there after you reload the page.

## Tech

HTML, CSS and plain JavaScript in one file. It uses the Canvas API for the route animation, inline SVG for the barcode, and localStorage to save data. There are no frameworks and no build step.

## Files

```
index.html                         # SmartPark v2 (current version)
original/SmartPark-Ultimate-v1.html # the first version, kept for reference
screenshots/                       # images used in this README
```
