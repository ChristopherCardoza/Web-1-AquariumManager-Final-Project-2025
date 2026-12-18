# Aquarium Manager

A web app for hobbyist fishkeepers who want one place to keep track of their aquariums. Instead of notes, screenshots, and half-remembered care sheets, a keeper can record each tank’s size, temperature, pH, and general hardness, attach a photo, and list the fish living in it with a quantity for each species. When adding fish, they can search by common or scientific name and see care details such as care level, temperament, whether the fish schools, and the water conditions and diet that species needs. The dashboard then shows every tank for the selected keeper, so it is easy to see what is already set up and to add, edit, or remove a tank.

## Purpose

Aquarium Manager was built in December 2025 as the final project for Web Programming 1 (Section 1, Fall 2025). The course asked for a complete web application with a designed interface, client-side pages, and a data source. This project uses that assignment to solve a real hobby problem: helping someone who keeps fish stay organized across more than one tank.


## Other details

- A keeper starts from a landing page, then picks a profile. Two sample profiles are included (a mixed community tank and a guppy fry tank), and a third profile can be created with a username and photo.
- Tank and profile data for the session are stored in the browser with `localStorage`, so the dashboard, create, and edit pages share the same keeper and tanks.
- Fish information comes from a small species catalog. Each fish has a minimum tank size, size, category, temperament, compatibility, schooling habit, care level, pH, GH, and temperature ranges, plus feeding notes.
- The pages can read that catalog from a local Express API backed by SQL Server (`GET /api/fish`, `/api/fish/:id`, and `/api/fish/search/:query`). The published GitHub Pages site uses built-in sample fish data, because the database server only runs locally.
- The interface was designed in Figma before it was built in HTML, CSS, and JavaScript with jQuery.


# Web-1-AquariumManager-Final-Project-2025

My final project for web

> December 2025

Project bio

**👉 Live Site:** https://christophercardoza.github.io/Web-1-AquariumManager-Final-Project-2025/

## Resources 🔗

Design Plans:

- https://www.figma.com/design/88yAw7TIuMgylEKMtCu6lR/Web-1-Section-1---Fall-2025?node-id=0-1&t=sTNgAcQ4EGMZJ4TO-1

## Database Schema 🗄️ 

![](./Screenshot%202025-11-28%20235830.png)
