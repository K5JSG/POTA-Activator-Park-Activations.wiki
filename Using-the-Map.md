# Using the Map

The map is an interactive view of every park (and nearby SOTA summit) in the state you've loaded, shown right on a real map you can pan and zoom around.

## Opening the map

1. Load a state (see [Loading Parks for a State](Loading-Parks-for-a-State)).
2. Load your ADIF log (see [Loading Your ADIF Log](Loading-Your-ADIF-Log)) — the map needs this too, so it can show which parks you've activated.
3. Click **Show Map...**.

The map opens in your regular web browser (whatever program normally opens web pages on your computer, like Chrome or Edge). The status line will say "Map opened in your default browser." when it's ready.

![The map showing a spread of park pins](screenshots/11-map-overview.jpg)

Looking up your activation history from POTA's website can take a little while the first time — a progress bar shows how far along it is.

## Understanding the pins

Every park shows up as a colored pin. The map's sidebar includes a legend explaining the colors:

- **Yellow** — a park you haven't activated yet.
- **Orange** — a boat-access-only park you haven't activated yet.
- **Green** — a park you've already activated.
- **Blue** — your own current location (only shown once the map has a GPS fix — see "Following your location" below).
- **Brown** — a SOTA summit.

## Clicking a pin

Click any park's pin to open a small popup showing:
- The park's name, elevation, county, and KFF reference.
- How many times the wider POTA community has activated it, and who most recently did, and when.
- How many times **you've** activated it, and the date of your most recent activation (shown in green), if any.

![A park's popup after clicking its pin](screenshots/12-map-pin-popup.jpg)

## The sidebar (layers panel)

Click the small button in the corner of the map (it looks like three stacked lines) to open or close the sidebar; click the **✕** inside the sidebar to close it again. Inside, you can turn different things on or off:

- **Base Map** — switch between a **Street** map and **Satellite** imagery.
- **Show** — **Worked** / **Not worked** show or hide pins for parks you have, or haven't, activated; **SOTA Summits** shows every currently valid SOTA summit in the state, whether or not it matches a loaded park.
- **Park Boundaries** — individual park boundary outlines, plus every National Scenic and Historic Trail grouped together under one expandable **Trails** heading, with a single checkbox that turns all trails on or off at once.

![The sidebar open, with SOTA summits and park/trail boundaries turned on](screenshots/13-map-boundaries-sota-trails.jpg)

## Following your location (live GPS tracking)

Click the location button on the map (near the bottom corner) to center the map on your own current location, using your computer or device's location service. Once you press it, the map keeps following your location automatically as you move — handy for navigating to a park while driving or hiking.

Your browser will ask permission to share your location the first time — you'll need to allow it for this to work.

## Right-click for measuring and location lookups

Right-click anywhere on the map to open a small menu:

![The right-click menu, with Measure distance and What's here?](screenshots/14-map-right-click-menu.jpg)

- **Measure distance** — click additional points on the map to build a path; a small panel appears showing the running total distance. Right-click again and choose **Clear measurement** (or click the **✕** on that panel) to start over. This is useful for checking exactly how close you'll be to a boundary, trail, or parking area.

![A measured path with the running distance shown](screenshots/15-map-measure-distance.jpg)

- **What's here?** — looks up and shows the approximate street address at that spot.

## Saving the map

Back in the main program window, click **Save Map...** to save the current map to a file on your computer. You can open that saved file again later — even with no internet connection — to look at the same pins and boundaries.

Next: [Two-fers and Three-fers (Xfers)](Two-fers-and-Three-fers)
