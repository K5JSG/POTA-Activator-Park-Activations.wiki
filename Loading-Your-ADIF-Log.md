# Loading Your ADIF Log

An **ADIF file** is a standard file format that logging programs (and the POTA website itself) use to store a record of every contact you've made. Loading your ADIF file lets this program figure out which parks you've already activated, so your park list can show you what's left to do.

## Steps

1. Load a state first (see [Loading Parks for a State](Loading-Parks-for-a-State)) — the park list needs to be on screen before you load your log.
2. Click **Load ADIF File...**.
3. In the window that opens, find and select your ADIF log file (it usually ends in `.adi` or `.adif`).
4. Click **Open**.

The program reads through your whole log and checks every contact against the park list. Any park you've activated gets marked **Completed** — and its whole row turns red with the text struck through, so completed parks stand out at a glance.

![Completed parks shown in red with struck-through text](screenshots/06-adif-loaded-completed-rows.png)

## Parks from other states

Your log might include activations from parks outside the state you currently have loaded. The program still finds those and reports them in the status line, for example:

> Marked 41 in-state park(s) complete. Found 1 out-of-state reference(s) in the ADIF, but none matched a park in the POTA master list.

Any out-of-state parks it *can* match get added to the bottom of your list too (shown with orange rows instead of red), so you don't lose track of them.

## Loading a new log later

If you add new contacts to your log after an activation, just click **Load ADIF File...** again and pick the updated file. It will re-check everything from scratch.

Next: [Understanding the Park List](Understanding-the-Park-List)
