Welcome to the GameSparks Doc wiki!

### v0.1.1 - Aug 16th 2018
- `editRoster`
    - add check to make sure inputted HPs are not higher than 100.
    - pass in the whole roster JSON to the event instead of passing in individual parameters.
- `submitEventLogs`
    - Unity:
        - add `characterUsed` and `characterRemainingHP` as `roundStats` to be sent along with eventLog.
    - Cloud code:
        - store `characterUsed` and `characterRemainingHP` as player's scriptData.

### v0.1.0 - Aug 15th 2018
- initial version