First public release.

FlightPlanner plans a glider ridge task for Microsoft Flight Simulator 2024: load the
task's `.pln` and the day's weather preset, and it works out what it thinks is the fastest
way round, using ridge lift on the windward faces and thermals where it has to climb. It
draws the result on the map, coloured by what the glider is doing, with a card at each node
giving the height and what to do next. It also shows a pilot's IGC flight against the plan,
and tracks the glider live from the simulator.

**Not for real flying.** The terrain, weather and lift are the simulator's.

### Getting started

Download the zip below, **unblock it before extracting** (right-click → Properties →
Unblock), and read the [README](../../blob/main/README.md). You will need a free NASA
Earthdata account for terrain heights — the app cannot plan a route without one, and the
README explains what to do.

The build is self-contained: no .NET runtime or Windows App SDK needed. Windows 10 (1809 or
later) or Windows 11, x64.

### Worth knowing

- The planner is about finding the strongest route; its times are estimates, and it is
  honest about where the lift is rather than how long the flight takes.
- It adds little on thermal-only tasks.
- The Earthdata token expires after about 60 days and has to be replaced.
- The app is not code-signed, so Windows SmartScreen warns on the first run.
- x64 only.
