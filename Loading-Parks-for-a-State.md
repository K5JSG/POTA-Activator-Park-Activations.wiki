# Loading Parks for a State

This is the first real step in using the program: getting the list of parks onto your screen.

## Steps

1. Click the **State** dropdown box near the top of the window.
2. Choose the state you want to work with (for example, Texas).
3. Click the **Load Parks for State** button.

![The State dropdown open, showing the list of states](screenshots/02-state-dropdown-open.png)

The program will now:
1. Download the current list of every POTA park in that state, straight from the official POTA website.
2. Look up which county each park is in.
3. Check each park's boundary against community map data, to see if it might be a "2-fer" or "3-fer" with another park (see [Two-fers and Three-fers](Two-fers-and-Three-fers)).
4. Check each park against national scenic and historic trails.
5. Check each park against SOTA summits (see [SOTA Summits](SOTA-Summits)).
6. Check whether each park is boat-access-only (see [Boat Access Only Parks](Boat-Access-Only-Parks)).

You'll see the status line at the bottom of the window update as each of these steps happens. For a big state with lots of parks, this can take a minute or two the first time. Just let it finish.

![The park list right after a state finishes loading](screenshots/05-loaded-parks.png)

When it's done, the status line will spell out exactly what it found — something like:

> Loaded 846 parks for NY. Matched boundary data for 702 of 846 parks; 208 may be part of an Xfer - verify overlap before claiming. Also found 2 national trail(s) whose route crosses this state (shown with their own state) - verify you're within 100 ft of the trail before claiming. 66 park(s) may contain a SOTA summit - verify you're within its Activation Zone before claiming a SOTA activation.

...and the list in the middle of the window will be full of parks.

## Loading a different state later

You can load a different state at any time — just pick a new state from the dropdown and click **Load Parks for State** again. This replaces the current list with the new state's parks.

## Why the first load takes longer

The very first time you load a particular state, the program has to download and check a lot of information. After that, most of this information is saved on your own computer, so loading the same state again later is much faster — and even works without an internet connection. See [Using the App Offline](Using-the-App-Offline) for details.

Next: [Loading Your ADIF Log](Loading-Your-ADIF-Log)
