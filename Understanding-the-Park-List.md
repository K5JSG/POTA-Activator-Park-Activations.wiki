# Understanding the Park List

Once you've loaded a state (and, ideally, your ADIF log too), the middle of the window fills with a table — one row per park. Here's what every column means.

| Column | What it means |
|---|---|
| Reference | The park's official POTA reference number, like `US-2001`. Click it to open that park's page on the POTA website in your browser. |
| Park Name | The park's official name. |
| Latitude / Longitude | The park's coordinates. |
| Grid Square | The park's Maidenhead grid square — a short code hams use to describe a location (for example, `FN23sx`). |
| Elevation (ft) | The park's elevation, in feet. |
| County | The county the park is in. |
| Xfer's | Other parks that might overlap this one, so one activation could count for more than one park. See [Two-fers and Three-fers](Two-fers-and-Three-fers). Click a reference inside this column to jump straight to that park's own row. |
| KFF Ref | The park's matching reference number in the WWFF/KFF program, if it has one. |
| SOTA Ref | Any SOTA summit that falls inside this park's boundary. See [SOTA Summits](SOTA-Summits). |
| State | The state the park is in. |
| Completed | Checked if your loaded ADIF log shows you've already activated this park. |
| Boat Access Only | Checked if this park can only be reached by boat. See [Boat Access Only Parks](Boat-Access-Only-Parks). |

![The park list right after loading a state](screenshots/05-loaded-parks.png)

## Rows change color to flag things worth noticing

- A park you've already activated turns its whole row **red** (with the text struck through), or **orange** with struck-through text if it's a park your ADIF log found outside the state you currently have loaded.
- A boat-access-only park you haven't activated yet turns its whole row a caution **orange**, so it stands out before you plan a trip there.

![Rows for already-activated parks in red, with struck-through text](screenshots/06-adif-loaded-completed-rows.png)

![Boat-access-only parks highlighted in orange](screenshots/08-boat-access-only-rows.png)

## Sorting the list

Click any column header to sort the whole list by that column. Click it again to reverse the sort order.

## Searching and filtering

Type into the **Search** box near the top of the window to instantly narrow the list down. Searching checks the park's reference number, name, county, grid square, state, and Xfer's column all at once — so typing "granite" would find a park named "Granite Ridge" just as easily as it would find a county called "Granite."

Clear the Search box to see the full list again.

![The Search box narrowing the list down to one park](screenshots/07-search-filtered.png)

## Jumping to another park from the Xfer's column

If a park's **Xfer's** column lists another park's reference number, click that reference number. The list will instantly jump to that other park's own row, so you can compare them without scrolling or searching by hand.

## Copying information out of the list

Right-click any cell in the list and choose **Copy** to copy that cell's text, ready to paste somewhere else (like a note-taking app or a message to a friend).

## The list can't be typed into

You can't type directly into the list to change a park's information — everything in it comes from POTA's own data, your ADIF log, or the program's own checks. If a **Boat Access Only** checkbox looks wrong, see [Boat Access Only Parks](Boat-Access-Only-Parks) for how to correct it.

Next: [Exporting Your Report](Exporting-Your-Report)
