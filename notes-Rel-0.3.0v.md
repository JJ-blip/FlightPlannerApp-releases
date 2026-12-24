Third public release: **dynamic weather**.

Tasks that come with a dynamic weather file (`.DWPR`), where the wind and thermals change as
the day goes on, are now planned in that changing weather, leg by leg. Static presets
(`.WPR`) plan exactly as before.

### What's new

- **Dynamic weather (.DWPR).** Task setup picks the task folder's `.DWPR` before any `.WPR`
  (**Change…** offers both), and shows how the wind changes, for example
  `270° 10 kt to 180° 10 kt over 60 min`. Plan Route then:
  - plans each leg in the weather at its expected mid-time, so a later leg gets the later
    wind and thermals;
  - makes the ridge wind stronger over high ground, about 1 kt per 1,000 ft above the
    weather's base elevation, and weaker below it, as the simulator does;
  - blends the thermal strength between the weather's stages.

  The route summary gains a **Weather** column (each leg's moment and wind), and Save Route
  keeps it, so Load Route brings the same weather back.
- **The wind card.** Click the **wind vane** to see the wind the what-if glider is using and
  why: the plan's wind for the leg it is on (with dynamic weather, that leg's weather and the
  wind over the ground beneath), and to set **your own wind** for that leg. The vane glows
  orange while your wind is in force; **Plan wind** goes back. Your wind is for trying
  things out: the what-if glider, arrival heights, speed to fly, the gap warning and the
  ridge click use it, **planning never does**. It lasts for the leg you set it on, and
  clears itself once the glider is well into another leg. **Shift + drag** on the vane
  still turns it. This works the same for static and dynamic weather; the what-if glider's
  editor no longer has wind fields.
- **The gap warning comes on earlier.** It now judges a pass or col by the height you'd
  arrive with on a straight glide into the wind, with no lift, and warns when that is
  300 ft short, at the last lift before a tight crossing. On the Barcelonnette task it
  warned the pilots who later landed out below the Col du Glandon while they were still on
  the crest.
- Smaller things: dynamic weather files that list their presets by number only are read
  (the SSC 2024 v2 presets are built in, or put the `.WPR` beside the `.DWPR`); the ridge
  click on a static plan now always uses that plan's preset.

### Getting started

Download the zip below, **unblock it before extracting** (right-click → Properties →
Unblock), and read the [README](../../blob/main/README.md). Updating from 0.2.x: extract over
the old folder or into a new one. Your tasks, saved routes, settings and downloaded tiles
stay where they are, and routes saved with 0.2.x load as before.

The build is self-contained: no .NET runtime or Windows App SDK needed. Windows 10 (1809 or
later) or Windows 11, x64. No account is needed.

### Worth knowing

- The application is cpu-intensive taking 10 mins on an I9 during the auto route planning stage.
- **Dynamic weather is new.** Its rules come from the simulator's own chart and from pilots'
  flights on two tasks so far; expect them to be refined as more tasks are flown.
- Each leg is planned in one wind, its weather at mid-leg. On a long leg while the wind
  turns quickly, the ends of the leg can be some way off that.
- A `.DWPR` the app cannot read (one from an unknown preset pack, say) is refused, naming
  the preset it can't find; put that preset's `.WPR` beside it, or plan with a `.WPR`.
- The planner is about finding the strongest route; its times are estimates.
- It adds little on thermal-only tasks.
- The app is not code-signed, so Windows SmartScreen warns on the first run.
- x64 only.
- **Not for real flying.** The terrain, weather and lift are the simulator's.
