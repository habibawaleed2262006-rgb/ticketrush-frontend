# TicketRush

Event booking app with a React front end and a .NET REST API.

**Live app:** https://habibawaleed2262006-rgb.github.io/ticketrush-frontend/

**API docs:** https://ticketrush-api.runasp.net/swagger

**API source:** https://github.com/habibawaleed2262006-rgb/ticketrushApi

## What it does

- Register and log in with JWT authentication
- Browse available events with their city and price
- Book a ticket for an event
- See only your own tickets

The API rejects empty buyer names and events that are sold out.

## Stack

React, Vite, ASP.NET Core, C#, SQLite, JWT

## Deployment

The front end is a static build served by GitHub Pages. The API runs separately, and its CORS policy allows this site's origin.

---
