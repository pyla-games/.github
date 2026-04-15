<div align="center">

![Pyla Banner](https://raw.githubusercontent.com/EndOverdosing/Pyla-API/refs/heads/main/static/images/banner.png)

# Pyla Games

**A unified game discovery ecosystem powered by a scraping-based API.**  
Personal use · Flask API · Multi-genre catalog

</div>

---

Pyla Games is a game discovery system that aggregates structured data from multiple sources through a unified API layer. It provides fast browsing, search, and detailed game pages with media, metadata, and download access.

The system is designed to keep everything lightweight and responsive, focusing on instant access to game listings and structured content.

> [!NOTE]
> Pyla Games is intended for **personal and experimental use only.**  
> Users are responsible for how content is accessed and must comply with applicable laws and the terms of service of upstream sources.

---

## Features

| Capability | Description |
|---|---|
| Game Discovery | Browse structured game listings across multiple genres |
| Search System | Full-text search with fast filtering and pagination |
| Rich Game Pages | Detailed metadata including descriptions and media |
| Media Proxying | Secure handling of images and video assets |
| Download Routing | Resolved download links through API layer |
| Responsive UI | Optimized for mobile and desktop browsing |

---

## API Layer

Pyla Games is powered by a Flask-based API that handles scraping, formatting, and delivery of structured game data.

It provides a unified interface for:
- Game browsing by genre
- Keyword-based search
- Detailed game metadata retrieval
- Media proxying for images and videos
- Download link resolution

---

## Core Behavior

- Centralized game metadata aggregation
- Stateless request handling for scalability
- Base64-encoded media routing
- Clean separation between frontend and API layer
- Fast, lightweight responses optimized for browsing

---

## Content Model

Each game entry typically includes:
- Title and identifier
- Description and metadata
- Screenshots and video previews
- Related recommendations
- Download endpoint

---

## Disclaimer

Pyla Games is provided for **personal and educational use only.**  
Users are responsible for complying with applicable laws and third-party content terms.

---

## License

MIT
