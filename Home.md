Welcome to the GameSparks Doc wiki!

### v0.1.2 - Aug 21st 2018
- Added matchmaking where rank will be secondary matcher.

### v0.1.1 - Aug 17th 2018
- In `PlayerManager.cs`
    - `editRoster`
        - add check to make sure inputted HPs are not higher than 100.
        - pass in the whole roster JSON to the event instead of passing in individual parameters.
    - add `lastUsedDate` and `lastHPAfterMatch` as properties to `CharacterInRoster`. These properties are accessible in `GetPlayerDetails()`.
- `submitEventLogs`
    - Unity:
        - add `characterUsed` and `characterRemainingHP` as `roundStats` to be sent along with eventLog.
    - Cloud code:
        - store `characterUsed` and `characterRemainingHP` as player's scriptData.
- `GameSparksSerializer.cs`
    - Change how DateTimes are parsed - they are now all standardized as UTC time and in the following format: `2018-08-17T04:59:06Z`

### v0.1.0 - Aug 15th 2018
- initial version