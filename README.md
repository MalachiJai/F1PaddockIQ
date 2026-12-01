
# F1PaddockIQ

F1PaddockIQ is a Formula 1 Discord bot designed to provide detailed race weekend information, Formula 1 news, past race data, technical analysis, and championship updates.

## Project Purpose

This project serves as an opportunity for me to develop new technical skills outside of the classroom while combining my interests in software development and motorsports.

The goal is to create a centralized and automated source of Formula 1 information that provides more than traditional race results and news updates.

## Project Status

**Currently in early development.**

## Planned Features

### News and Announcements
- [ ] Formula 1 news
- [ ] Driver transfers and contract announcements
- [ ] Team announcements
- [ ] New livery reveals
- [ ] New helmet designs
- [ ] Merchandise releases
- [ ] News categorization and duplicate prevention
- [ ] Confirmed news and rumor identification

### Race Weekend Information
- [ ] Grand Prix calendar
- [ ] Race weekend schedules
- [ ] Automated session reminders
- [ ] Localized session times
- [ ] Circuit weather forecasts
- [ ] Practice results
- [ ] Qualifying results
- [ ] Sprint qualifying results
- [ ] Sprint race results
- [ ] Race results
- [ ] Confirmed starting grids
- [ ] Post-session classification corrections

### Performance Analytics
- [ ] Year-over-year practice time comparisons
- [ ] Year-over-year qualifying time comparisons
- [ ] Constructor performance comparisons
- [ ] Individual driver performance comparisons
- [ ] Teammate comparisons
- [ ] Fastest individual sector times
- [ ] Year-over-year sector comparisons
- [ ] Theoretical fastest lap calculations
- [ ] Q1, Q2, and Q3 breakdowns
- [ ] Long-run pace analysis
- [ ] Historical circuit records
- [ ] Telemetry comparisons

### Tire and Strategy Analysis
- [ ] Weekend tire compound allocations
- [ ] Individual driver tire usage
- [ ] Remaining tire set inventories
- [ ] New and used tire identification
- [ ] Estimated tire degradation analysis
- [ ] Stint performance comparisons
- [ ] Pre-race strategy analysis

### Technical Intelligence
- [ ] Constructor upgrade tracking
- [ ] Individual car component upgrade history
- [ ] Power unit component allocation tracking
- [ ] Remaining penalty-free component allowances
- [ ] Gearbox changes and applicable restrictions
- [ ] Mechanical retirement tracking
- [ ] Constructor reliability statistics
- [ ] FIA technical document integration
- [ ] Confirmed FIA penalties and decisions

### Pit Stop Analysis
- [ ] Individual pit stop times
- [ ] Pit lane time analysis
- [ ] Fastest pit stop rankings
- [ ] Constructor pit stop averages
- [ ] Season-long pit stop performance

### Championship Tracking
- [ ] World Drivers' Championship standings
- [ ] World Constructors' Championship standings
- [ ] Championship position changes
- [ ] Points gained per race weekend
- [ ] Championship points gaps
- [ ] Championship clinching scenarios

### Discord Integration
- [ ] Interactive slash commands
- [ ] Automated news notifications
- [ ] Configurable reporting channels
- [ ] Team-specific subscriptions
- [ ] Individual notification preferences
- [ ] Spoiler protection
- [ ] Delayed result notifications
- [ ] Opt-in results channels
- [ ] Administrator configuration commands

### Development and Infrastructure
- [x] Initial GitHub repository creation
- [ ] Project documentation
- [ ] Discord bot registration
- [ ] Database integration
- [ ] External API integration
- [ ] Automated task scheduling
- [ ] Error handling and logging
- [ ] Data validation
- [ ] Automated testing
- [ ] Docker integration
- [ ] Continuous integration
- [ ] Production deployment

## Proposed Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Primary programming language |
| discord.py | Discord bot integration |
| PostgreSQL | Database management |
| FastF1 | Historical timing and telemetry |
| OpenF1 | Session and timing data |
| Jolpica-F1 | Historical results and standings |
| Open-Meteo | Weather forecasts |
| Pandas | Data processing and analysis |
| Matplotlib | Statistical visualizations |
| pytest | Automated testing |
| Docker | Containerization and deployment |
| GitHub Actions | Continuous integration |

The technology stack is subject to change throughout development.

## Development Principles

- Prioritize accuracy and reliability above all. 
- Use verifiable and reputable data sources.
- Distinguish confirmed information from estimates.
- Never fabricate unavailable data.
- Protect user preferences and prevent unwanted spoilers.
- Maintain modular, documented, and maintainable code.
- Respect external data usage and redistribution policies.

## Project Documentation

- [Requirements](REQUIREMENTS.md)
- [Architecture](ARCHITECTURE.md)
- [Data Sources](DATA_SOURCES.md)
- [Development Roadmap](ROADMAP.md)
- [Development Guidelines](AGENTS.md)

## Disclaimer

F1PaddockIQ is an independent, unofficial fan project and is not affiliated with Formula 1, the FIA, or any Formula 1 constructor.

All trademarks and third-party data remain the property of their respective owners.

## Author

Developed as an independent learning and portfolio project by Malachi Jai Arzola.
