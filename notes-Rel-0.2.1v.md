Second public release.

**No account needed any more.** Ground heights now come from the Copernicus DEM, downloaded
anonymously as needed. The NASA Earthdata token is no longer required; if you have one in
`.env` it is only used as a fallback, and you can delete it.

### What's new

- **Second lines.** Where two routes on a leg are too close for the planner to call, it
  shows the other one too, dashed, with its time difference. Click it and choose
  **Use this line** to fly it; the route summary follows your choice and Save Route keeps it.
  **File ▸ Route ▸ Show Alternative Lines** hides them once you have chosen.
- **One leg at a time.** The ◀ All ▶ control shows the whole route or a single leg; following
  the glider, the next leg appears as the turnpoint nears.
- **Fly-through.** In 3D, **Fly** flies the plan through the terrain in a chase view, with
  the wind direction, faster through the climbs, kept in step with the profile.
- **Turn sign** for the plan's next turn, and every task waypoint named on the map.
- **Load Route** opens the task the route was planned from, with its weather and glider,
  and centres the map on it, so you can plan again straight away. (Routes saved with
  0.1.x load as before, without their task.)
- **Planner:** a steep-face correction to ridge lift, a higher ridge-lift ceiling, planned
  airspeeds held to the B21 tracker's 154 kt Vne, and what-if arrival heights at the
  MacCready speed-to-fly.
- Smaller things: **Show Plan Summary** is now **Show Route Summary**; clearer progress text
  while planning; the status line no longer covers the menu; a message if you plan with no
  task loaded.

### Getting started

Download the zip below, **unblock it before extracting** (right-click → Properties →
Unblock), and read the [README](../../blob/main/README.md). Updating from 0.1.x: extract over
the old folder or into a new one; your downloaded tiles in `c:\temp\dem` are still used.

The build is self-contained: no .NET runtime or Windows App SDK needed. Windows 10 (1809 or
later) or Windows 11, x64.

### Worth knowing

- The planner is about finding the strongest route; its times are estimates.
- It adds little on thermal-only tasks.
- The first plan in a new area downloads elevation tiles (about 43 MB each), so it takes a
  little longer.
- The app is not code-signed, so Windows SmartScreen warns on the first run.
- x64 only.
- **Not for real flying.** The terrain, weather and lift are the simulator's.
