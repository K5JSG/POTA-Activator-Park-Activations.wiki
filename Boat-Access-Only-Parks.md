# Boat Access Only Parks

Some parks can only be reached by boat — there's no road or trail that gets you there on land. The program automatically flags these using POTA's own published park data. A boat-access-only park you haven't activated yet gets a checked **Boat Access Only** box and its whole row turns orange in the park list, and shows up as an orange pin on the map (see [Using the Map](Using-the-Map)).

![Boat-access-only parks with orange rows and a checked Boat Access Only box](screenshots/08-boat-access-only-rows.png)

## Where this information comes from

This isn't guessed — it's based on the "access methods" POTA itself lists for each park. Once the program checks a park, it remembers the result permanently, so it doesn't need to ask again every time you load that state.

## If a flag looks wrong

Because this is based on POTA's own listed data, it's occasionally out of date or incomplete for a particular park. If you know for certain that a park is (or isn't) boat-access-only and the program has it wrong, you can correct it yourself:

1. Close the program.
2. Open File Explorer and go to this folder (you can paste this path into the File Explorer address bar):
   `%LocalAppData%\POTA Activator Park Activations`
3. Open (or create) a file there named `BoatAccessOnlyParks.csv` using a plain text editor like Notepad.
4. Add a line for the park, in this format:
   ```
   US-1234,true
   ```
   (Use the park's reference number, a comma, then `true` if it's boat access only, or `false` if it isn't.)
5. Save the file and reopen the program.

Your correction now overrides the program's own automatic check for that park, every time you load that state.

Next: [Using the App Offline](Using-the-App-Offline)
