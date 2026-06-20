# Carbon Footprint Awareness Platform

This project is a browser-based application for tracking, calculating, and reducing a person's daily environmental footprint.

## Main Features

- Daily tracker for car travel, public transport, electricity, cooking gas, meals, water, shopping, and waste.
- Carbon footprint calculation in kg CO2e.
- Category breakdown for Transport, Energy, Food, and Lifestyle.
- Daily target comparison.
- Seven-day progress chart.
- Personalized reduction suggestions based on the highest emission category.
- Action checklist for systematic habit improvement.
- Saved history using browser localStorage.

## Calculation Method

Each activity is multiplied by an emission factor. For example:

- Car travel: `0.192 kg CO2e per km`
- Public transport: `0.055 kg CO2e per km`
- Electricity: `0.82 kg CO2e per kWh`
- Cooking gas: `2.98 kg CO2e per kg`
- High-carbon meal: `3.3 kg CO2e per meal`

The app adds category totals and then calculates the selected day's total footprint.

## Efficiency and Security Notes

- The app is a single static HTML file, so it runs quickly without a backend server.
- No login, cookies, API calls, tracking scripts, or external libraries are used.
- User data is stored only in the browser with `localStorage`.
- Inputs are numeric fields with minimum values to avoid invalid negative activity data.
- The interface is responsive for desktop and mobile screens.

## How to Run

Open `index.html` in a browser, or serve the `outputs` folder with any local static server.
