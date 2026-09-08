🗺️ HAD - Home Assistant Dashboard: Development Roadmap

This checklist organizes the requested features into logical development phases, focusing on UI polish, core layout capabilities, security, new productivity integrations, and advanced homelab monitoring.

Phase 1: Layout & Core UI Polish

Enhancing the look, feel, and navigation of the existing dashboard.

[X] Icon-Only Tabs: Update the Media Player and Automations page tabs to display only icons (matching the styling of the Rooms view).

[X] Page Visibility Toggles: Implement a setting to let users hide/show specific pages from the main navigation menu (e.g., hiding "Vacuums" if they don't own one).

[X] Entity Visibility Redesign: Overhaul the "Entities Visibility" section in Settings. Create a responsive, user-friendly interface (e.g., searchable lists, bulk toggles, clear categorizations) that works beautifully on both desktop and mobile.

[ ] Entity Control Popups: Redesign the device control popups/drawers (lights, climate, fans, covers, etc.) to improve touch-friendliness, visual aesthetics, and layout consistency across different device types.

Phase 2: The Global Edit Mode & Overview

Giving users the power to customize their space and building the ultimate summary screen.

[ ] Interactive Edit Mode (Grid & Resize):

   [ ] Implement a visual grid overlay when "Edit Mode" is active.

   [ ] Support drag-and-drop repositioning of widgets/tiles.

   [ ] Add resize handles to tiles (e.g., spanning 1x1, 2x2, 4x2).

[ ] Ultimate Overview Dashboard: Rebuild the /overview route to act as a dynamic, intelligent summary containing:

   [ ] Favorite entities/rooms.

   [ ] "On" devices (lights, switches, media currently active).

   [ ] Mini Alarm Control Panel.

   [ ] Mini Vacuum status widget.

   [ ] Security perimeter summary (open windows/doors).

   [ ] Active timers on entities (window open since ..., light on since ...).

Phase 3: Configuration & Deep Integrations

Allowing users to easily map their specific hardware ecosystem into the app.

[ ] Custom Entity Mapping: Build an interface allowing users to edit predefined entities and explicitly select their own (overriding the app's auto-detection).

[ ] Brand-Specific Integration Selectors: Create dedicated onboarding/mapping presets for popular hardware ecosystems:

   [ ] Vehicles: BMW, Mercedes, Ford.

   [ ] Networking: UniFi, TP-Link.

   [ ] NAS/Storage: Synology, Ugreen.

Phase 4: Security Enhancements

Refining the security hub and camera streams.

[ ] Alarm Panel Redesign: Redesign the Alarm Control Panel UI, specifically focusing on how bypassed entities (e.g., open windows ignored during arming) are displayed and managed.

[ ] Camera Live Feeds: Finalize and polish the camera live feeds (ensuring the WebRTC/Preview mode architecture is fully deployed across the overview and security pages).

Phase 5: Productivity & Daily Life

Expanding the dashboard beyond smart home control into daily household management.

[ ] To-Do & Reminders: Build a dedicated page integrating Home Assistant's todo entities (Shopping lists, Reminders, general tasks).

[ ] Calendar Integration: Build a Calendar view fetching data from Home Assistant's calendar entities, displaying upcoming family events and schedules.

Phase 6: Advanced Integrations & Homelab

Bringing broader network and server management into the dashboard by expanding existing views.

[ ] AdGuard Home Analytics (Network Page):

   [ ] Fix and optimize the AdGuard analytics charts (resolving data mapping or Visx rendering issues).

[ ] Media Servers / Arr Stack (Media Page):

   [ ] Integrate Radarr, Sonarr, and Jellyseerr into the Media view.

   [ ] Build a "Library & Requests" sub-tab showing "Recently Added" posters, "Upcoming" releases, and Jellyseerr pending approval requests.

[ ] qBittorrent (Media or System Page):

   [ ] Monitor active downloads, seed status, and live transfer speeds.

   [ ] Create a minimalist active transfers list with MagicUI progress bars and real-time up/down speed indicators.

[ ] Infrastructure & Uptime (System Page):

   [ ] Integrate Uptime Kuma (or similar) for a global service health status grid (green/red pills for active services).

   [ ] Add Docker container monitoring (status, CPU/RAM usage) via Portainer or custom integrations.

   [ ] Expand the /system page with a "Services" tab, featuring interactive container badges that allow you to tap to Stop/Start/Restart specific Docker containers right from the dashboard.