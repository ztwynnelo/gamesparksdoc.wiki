See `EventLogger.cs`.

Start by calling `Initiate(string myRoomId)` with a room ID that's unique to the current match. You can use the Photon room ID here.

Then run `LogEvent(string eventName)`, with the event name `tWitnessed` and `tEarned`. `tWitnessed` is for when the current player witnesses player 2 earning a tryllium, and `tEarned` is for when the current player earn a tryllium.

After the game is over, run `SendLogsToServer()` to send the logs to the server for scrubbing.

Currently the only events that are scrubbable are `tWitnessed` and `tEarned`. The only stats saved are `avgTEarned` and `maxTEarned`.


