# Project Architecture Design

## Architecture Overview
The service is a modular, functional, and database-driven system designed to track stock prices and news, identifying correlations between hype (news) and price changes. Here's the architecture:

### Database Layer
- Stores company data, news, stock prices, and correlations using PostgreSQL.
- Tables: Companies, News, StockPrice, Correlation.

### Data Collection Layer
- **News Fetcher**: Fetches news from Yahoo Finance RSS using `yahoo_fin`.
- **Stock Price Tracker**: Fetches stock prices using `yahoo_fin`.
- Both run as scheduled jobs every 10 minutes via `apscheduler`.

### Data Processing Layer
- **Correlation Analyzer**: Analyzes stock price changes and correlates them with news, updating the Correlation table.

### API Layer
- Built with FastAPI to expose endpoints for retrieving correlation data.
- No real-time tracking; uses a 10-minute delay as per tips.

## Why This Approach?
- **Functional Programming**: Pure functions ensure predictable data transformations (e.g., fetching, analyzing), aligning with the style requirement.
- **Cron-Based**: A 10-minute delay avoids WebSocket complexity, making the system simpler and more reliable for periodic updates.
- **Database-Driven**: Persistent storage enables historical analysis and correlation tracking, meeting the hype-price relationship goal.
- **FastAPI**: Lightweight and async-friendly, suitable for a simple API without real-time needs.
- **Yahoo_fin**: Chosen over official APIs to avoid OAuth complexity, as per the tips.