<p align="center"><img src="screenshots/logo.png" alt="Tabletap" width="360"></p>

<h3 align="center">Scan the table, order from the seat, and the kitchen has it.</h3>

> **This is a showcase.** The source code is private, and every screen, clip and video here uses **demo data**: a sample restaurant, sample dishes and sample prices. No real payment is taken.

## Watch it

[![Watch the tour](screenshots/kitchen-allergy.jpg)](video/Tabletap-tour.mp4)

**[Full tour, 2 min 36 s](video/Tabletap-tour.mp4)**: the guest's phone and the kitchen screen side by side, recorded from the running app.
**[Short vertical cut, 53 s](video/Tabletap-short.mp4)**.

## In motion

| Order reaches the kitchen | Tear off the receipt |
|---|---|
| ![An order appearing on the kitchen screen](gifs/order-to-kitchen.gif) | ![The receipt torn off and saved as a PDF](gifs/tear-the-receipt.gif) |

**Arrange the floor like the real room**

![Tables being dragged into place on the floor map](gifs/arrange-the-floor.gif)

## What it handles

Ordering is the easy part. The work is in everything that goes wrong on a busy evening: a dish sells out, a guest changes their mind, food comes back, two people pay half each, someone asks for water.

**[Read the situations it covers](docs/FEATURES.md)**

## Screens

<table>
<tr><td width="50%"><b>The menu opens from the table's QR code</b><br><img src="screenshots/menu.jpg"></td><td width="50%"><b>Order with a note for the kitchen</b><br><img src="screenshots/order.jpg"></td></tr>
<tr><td><b>An allergy note waits until the cook has seen it</b><br><img src="screenshots/kitchen-allergy.jpg"></td><td><b>The receipt saves as a PDF</b><br><img src="screenshots/receipt-pdf.jpg"></td></tr>
<tr><td><b>Water, cutlery, cleaning or the bill in one tap</b><br><img src="screenshots/water-call.jpg"></td><td><b>Sold out is one switch</b><br><img src="screenshots/sold-out.jpg"></td></tr>
<tr><td><b>Rush hour on one screen</b><br><img src="screenshots/rush-hour.jpg"></td><td><b>Live floor map</b><br><img src="screenshots/floor-map.jpg"></td></tr>
<tr><td><b>Tap a table to see what it is waiting for</b><br><img src="screenshots/table-info.jpg"></td><td><b>The map rearranged to match a room</b><br><img src="screenshots/your-room.jpg"></td></tr>
</table>

## How it fits together

```mermaid
flowchart LR
    QR[QR code on the table] --> G[Guest's phone<br>menu, order, receipt]
    G <--> B[(One shared board<br>orders, calls, bills)]
    B <--> K[Kitchen screen<br>Orders · Tables · Menu]
    K --> F[Floor map]
    K --> R[Day's numbers]
```

## Facts

| | |
|---|---|
| What | Scan-and-order for small restaurants and cafés |
| Screens | Guest's phone, one kitchen screen, printable table QR codes |
| Built with | React, TypeScript, Vite, Tailwind CSS |
| Tested | 65 restaurant situations, a 400-order day and 20,000 random actions, run automatically |
| Status | Working demo. Phone and kitchen were tried together on one Wi-Fi network |
| Not built yet | Online server, staff logins, online payment, GST invoice |
| Pictures | Dish images are AI-generated samples |
| Source | Private |

---

Copyright © 2026 Khushal. All rights reserved.
