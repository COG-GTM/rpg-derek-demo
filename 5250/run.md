# Run PROCESS on the 5250 green screen (manual)

Use these steps when the IBM i has no SSH (so [`../ssh/run.sh`](../ssh/run.sh) can't be used);
5250 (telnet) is essentially always available. This page doesn't connect to anything — you
type each command by hand in your green-screen session.

The examples use library `DEREKWU1`; substitute your own library name.

## Steps

1. Open the green screen and connect to your IBM i, e.g.:

   ```
   tn5250 pub400.com
   ```

   (Or use IBM ACS / any 5250 emulator.)

2. Sign on with your user profile and password.

3. At the `Selection or command  ===>` line, type this and press **Enter**
   (adds 1 to every row in `DEREKWU1/ITEMS`):

   ```
   CALL PGM(DEREKWU1/PROCESS)
   ```

   A blank command line with no error message means it ran. Then see
   [`show.md`](show.md) for the commands to view the new values.

## Note

5250 can't upload your source or compile, so the program and tables must already exist
(deploy them once with [`../ssh/run.sh`](../ssh/run.sh), FTP, or IBM ACS).
