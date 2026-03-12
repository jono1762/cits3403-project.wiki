# Project Name: Global Explorer (Situation Board)
Tech Stack: Flask (Backend), SQLite/SQLAlchemy (Database), Bootstrap 5 (UI Framework), Globe.gl or Leaflet.js (Map Rendering).
Core Objective: A community-driven, geospatial dashboard where users report and verify local situations (weather, hazards, traffic) in real-time.

## Epic 1: User Identity & Social Profiles
Fulfills the "Login/Logout", "Persistence", and "View other users' data" assignment requirements.

Authentication System: * Secure user registration and login forms.

Session management to track which user is creating or verifying a report.

Public User Profiles:

A dedicated profile page (/user/<username>) displaying their avatar and a short bio.

Social Links: Clickable Bootstrap icons linking to their Instagram, YouTube, or personal websites.

The "Rap Sheet": A scrollable feed of all active and past reports submitted by this user.

Gamification & Trust Engine:

A calculated "Trust Score" based on how many times their reports have been verified by others.

Dynamic Titles: Automated badges displayed on their profile and posts based on their score and frequent categories (e.g., "Traffic Master", "Weather Veteran", "Rookie Spotter").

(Delegation: Assign to a teammate to build the Bootstrap forms and Profile Card UI).

## Epic 2: The Geospatial Dashboard (Main UI)
Fulfills the "Engaging" and "Intuitive" assignment requirements.

The Interactive Map: * The central UI component (either a 3D globe or a flat 2D map) displaying active reports as color-coded pins.

Red = Emergency/Hazard, Yellow = Traffic/Weather, Blue = General Noise/Info.

Sidebar Navigation & Filtering:

A fixed left-hand sidebar containing the primary categories.

Clicking a category (e.g., "Hazards") dynamically filters the map to only show those specific pins.

Location Search:

A top navigation bar allowing users to search for a specific country or suburb (e.g., jumping the map view directly to Kewdale or the Perth CBD).

(Delegation: Best suited for you or the strongest frontend team member to connect the JavaScript map library to the layout).

## Epic 3: Incident Reporting Engine
The core data input mechanism.

The "Report Situation" Form:

A clean interface containing a Category dropdown, a Location text input, and a Description text area.

Geocoding Logic:

The system must convert the user's typed location into precise Latitude and Longitude coordinates so it can be plotted on the map.

(Delegation: Assign to a beginner teammate. It is a standard HTML/Bootstrap form that just needs to look clean).

## Epic 4: Community Verification (The Feed)
Fulfills the "Effective" community value requirement.

The Localized Feed Panel:

When a user clicks a map pin or searches a location, a side panel displays the detailed report.

The "Confirm" Mechanism:

A button on each report allowing other logged-in users to verify the situation is real and still active.

Clicking this button prevents duplicate votes and automatically increases the original poster's Trust Score.

Automated Time-to-Live (TTL):

A backend rule that automatically archives or hides reports that are older than 24 hours to keep the map clear of outdated data.

(Delegation: You will handle the Python/SQLAlchemy backend logic for the TTL and score calculations, while a teammate designs the Bootstrap cards for the feed).