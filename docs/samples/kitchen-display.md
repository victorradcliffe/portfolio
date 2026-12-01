---
title: Kitchen display system guide
kicker: User guide · Restaurant technology
summary: A hardware overview and user guide for a restaurant kitchen display, written for owners choosing hardware and for the line cooks who use it every shift.
tags: [User guide, Hardware overview, Restaurant POS]
template: sample.html
hide:
  - navigation
---

!!! info "About this sample"
    This sample is modeled on point-of-sale documentation I've written. The product, company, specifications, and workflow details are fictional.

## Hardware overview

The **Saltbox Expo** kitchen display replaces paper tickets with a touchscreen on the line. Each order appears on screen the moment it's sent from the register, sorted by when it came in. As an order ages, its header changes color, so cooks can see at a glance what's falling behind. When a dish is ready, a cook taps it to mark it done.

### Display specifications

| Specification | Details |
|---|---|
| Screen | 21.5-inch, 1920 × 1080, 16:9 |
| Touch | 10-point capacitive, glove-friendly mode |
| Processor | 8-core ARM, 2.0 GHz |
| Memory and storage | 8 GB RAM, 64 GB storage |
| Connectivity | Ethernet or Wi-Fi 6 |
| Operating system | Android 13 |
| Rating | IP54 front panel (splash and grease resistant) |
| Weight | 9.4 lb |

### Mounting options

- Wall mount (VESA 100)
- Under-shelf bracket for tight line stations
- Countertop stand for expo and pickup windows

## Using the kitchen display

When a server or cashier sends an order from the register, it appears on every kitchen display assigned to that order's items. A grill station sees only grill items, while the expo screen sees the whole order.

!!! note
    The kitchen display needs a network connection to your Saltbox register. If the connection drops, the display keeps showing current orders and catches up automatically when it reconnects.

### Screens

| Screen | What it's for |
|---|---|
| **Queue** | Orders waiting to be made, oldest first |
| **Done** | Orders marked complete in the last 30 minutes. Tap one to bring it back to the queue. |
| **Totals** | A running count of each item across every open order, so the line knows how many to fire at once |

### Order timer colors

Each order's header changes color based on the time limits a manager sets in the back office.

| Color | Meaning |
|---|---|
| Green | On time |
| Amber | Running late: past the first time limit |
| Red | Overdue: past the second time limit |

### Working with orders

- **Mark an item done:** tap the item. It's crossed out, and the rest of the order stays on screen.
- **Mark an order done:** tap the order's header. The whole order moves to **Done**.
- **Bring an order back:** open **Done** and tap the order to return it to the queue.
- **Added items:** if a server adds to an order after sending it, the new items appear in the same ticket under an **ADDED** label.
- **Long orders:** an order too tall for one column continues in the next column, marked **CONT.**
- **Voided items:** items voided at the register show with a line through them. Tap them to clear them from the screen.
