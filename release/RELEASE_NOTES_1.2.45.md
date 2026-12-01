# Anvira Notes 1.2.45

A fix for updating Anvira Runtime.

## Fixed
- **Runtime updates finish again:** on some PCs, **Update Anvira Runtime** got to 99%, then offered the same update again, every time. A part of the old runtime (its model server) was still running, so Windows would not let its files be replaced. The app now waits for the old runtime to close, closes anything of it that is left, and then puts the new files in place.
- **No more sitting at 99%:** once the download is done, the button says **Installing update** while the new files go in.
- **A clearer message if it still cannot finish:** it says the old runtime was still running and to restart the PC, then update before loading a model.

Your models and settings are kept.
