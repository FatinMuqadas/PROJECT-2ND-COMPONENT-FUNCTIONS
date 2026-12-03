# Smart Travel Planner

A menu-driven, modular C++ console application built using functions and structured programming concepts. It allows users to select a travel destination, customize trip duration, group size, and optional activities, compute itemized travel costs, and check whether the trip stays within their budget.

## Features
* **Interactive Menu System:** Plan a new trip, preview destination rates, or exit cleanly with input validation across all prompts.
* **Destination & Rate Catalog:** Supports four destinations (**Murree**, **Hunza Valley**, **Swat**, and **Naran**) with distinct per-room accommodation, round-trip transport, and daily meal rates in PKR.
* **Automated Room & Night Calculation:** Automatically computes required rooms (`2` travellers per room) and nights (`days - 1`).
* **Custom Activity Selection:** Lets users add multiple non-duplicate activities (**Sightseeing**, **Hiking**, **Boating**, **Museum**, **Adventure**) and scales costs per traveller.
* **Budget Comparison & Summary:** Compares the total estimated cost against the user's budget (displaying remaining balance or over-budget amount) and prints a complete itemized trip summary.

## Destination Rates (PKR)

| Destination | Accommodation (per room/night) | Transport (per person, return) | Food (per person/day) |
| :--- | :---: | :---: | :---: |
| **Murree** | Rs. 9,000 | Rs. 4,000 | Rs. 3,000 |
| **Hunza Valley** | Rs. 12,000 | Rs. 15,000 | Rs. 3,000 |
| **Swat** | Rs. 8,000 | Rs. 6,000 | Rs. 2,000 |
| **Naran** | Rs. 10,000 | Rs. 8,000 | Rs. 2,500 |

## Program Architecture (Functions)
* `menuDisplay()` — Displays the main menu options.
* `Destination()` / `ViewDestination()` — Displays destination pricing and validates user selection (`1–4`).
* `Travellers()` & `Days()` — Validates traveller count (`1–10`) and trip duration (`1–30` days).
* `Accommodation()`, `Food()`, `Transport()` — Computes individual expense categories based on destination rates.
* `Activities()` — Manages interactive activity selection without duplicates and calculates total activity fees.
* `budget()` — Evaluates total trip expenses against the user's entered budget.
* `TripSummary()` — Prints the final breakdown of destinations, expenses, and selected activities.

## How to Run
1. Open the `.cpp` source file in **Visual Studio** (or compile via `g++`):
   ```bash
   g++ SmartTravelPlanner.cpp -o SmartTravelPlanner
   ./SmartTravelPlanner
