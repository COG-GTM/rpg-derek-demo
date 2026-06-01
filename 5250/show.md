# Show the data on the 5250 green screen (manual)

Use these steps when the IBM i has no SSH (so [`../ssh/show.sh`](../ssh/show.sh) can't be used).
This page doesn't connect to anything — you type each command by hand in your green-screen
session. It's read-only — it doesn't change any values.

The examples use library `DEREKWU1`; substitute your own library name.

## Steps

1. Open the green screen and connect to your IBM i, e.g.:

   ```
   tn5250 pub400.com
   ```

   (Or use IBM ACS / any 5250 emulator.)

2. Sign on with your user profile and password.

3. At the `Selection or command  ===>` line, type each command and press **Enter**.
   Each opens a full-screen report; press **F3** (Exit) to come back.

   Current quantities:

   ```
   RUNQRY *N DEREKWU1/ITEMS
   ```

   When the program last ran:

   ```
   RUNQRY *N DEREKWU1/LASTRUN
   ```

   (`DSPPFM FILE(DEREKWU1/ITEMS)` also works to browse the raw records.)
