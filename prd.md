=# Dune

## What is Dune?
Based on your notes, here is a refined description of Dune.

Dune is a holistic personal finance platform that bridges the gap between daily expense tracking and long-term wealth management. It acts as a unified dashboard to visualize your comprehensive financial health, offering both a snapshot of your current net worth and a predictive roadmap for your future financial growth.

Core Value Proposition: Unlike simple trackers that look backward at what you spent, Dune looks forward. It integrates your daily habits with your investment portfolio to show exactly how your spending decisions today impact your net worth tomorrow.

Key Features:

- Unified Net Worth Dashboard: Aggregates finances across disparate apps and services for a single, real-time view of your assets and liabilities.
- Intelligent Expense Management: Tracks both variable daily expenses and fixed recurring subscriptions (rent, utilities), providing alerts for upcoming deductions.
- Investment & Growth Projectors: Tracks asset allocation and visualizes real-time investment growth (e.g., stocks) to forecast future wealth.
- Financial Impact Analysis: Simulates how specific expenses or lifestyle changes will affect your long-term net worth trajectory.


## What do we need?
- **Core Data Store**: For historical expenditure, assets, and liabilities.
    - Categorized: debit, credit, investment, internal transfers.
- **Forecasting Engine**: Logic for "Financial Impact Analysis" and future net-worth projections.
- **Background Scheduler**: For recurring subscription alerts and automated data refreshing.
- **APIs**: For accessing the data and triggering calculations.
- **UI/Frontend**: For the unified dashboard and interactive scenario planners.

## Nice to have
- **Integration Layer**: To aggregate data from Market Data (Stocks/Crypto prices)
- **Budgeting Support**: 

## How to build it?
# What do we need?
- UI: Tanstack Start
- API: FastAPI
- DB: Postgres (Supabase or Neon)
- Timeseries DB (TimescaleDB)
- Object Storage (Supabase / S3 Compatible storage)
- LLM (say, Gemini w/ OpenRouter)
- Background Scheduler (Supabase Edge Functions)
- Email Sending: Nodemailer
- Inbound Email Attachments
    - Cloudflare Workers
- Docker support
- ? Bash script to setup and run the app, run tests, set up development environment