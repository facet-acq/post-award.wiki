Welcome to the post-award wiki!

# Purpose

This project exists to provide an open source alternative to current entitlement systems used in government and serves as a part of the facet-acq organization to create an entirely open source Procurement-to-Payment alternative to the monoliths currently leveraged in this space.

# Contributing

All contributions are welcome! While I can draw on my past experience in these processes and openly available research, my background is heavily on the accounting side so please consider contributing to clarification (grooming) of intent and business value, code, design or any other form!

## Norms

In an environment dominated by monoliths, agility is key to the success of this and any facet-acq project. This is the single guiding principle.

### Goals/Initial Decisions

- VueJS for the UI 
  - designed as a single page application
  - Bulma.io as a UI framework
  - Web Sockets (avoid polling)
- Laravel for the application layer/backend
  - Php 7.1+
  - Authorization with JWT
- PostgreSQL for the database
- Automated test coverage
- Git Flow patterns

## Getting Started

### Business/General

Please open an issue, leave a comment or send me a message if you're interested in playing a role in this project. 

### Technical 

For technical contributors please set up your local environment using Laravel Valet, PostgreSQL 10+ and Redis for caching and session management. If you're new to Laravel, please consider [laracasts education courses](https://laracasts.com). They are an amazing resource on Laravel, Vue and modern coding practices.