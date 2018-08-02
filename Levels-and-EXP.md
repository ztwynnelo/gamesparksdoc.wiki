The current implementation of level is as follows:

Win - 100 exp

Loss - 50 exp

Every 1000 exp will yield a level up.

***

The level numbers are initiated in the very beginning in the `RegistrationRequest` (cloud code) with the following lines:
```
Spark.getPlayer().setScriptData("exp", 0);
Spark.getPlayer().setScriptData("level", 1);
```

Then it gets updated every time the module `processLevel` is called.

Currently it's being called in `ChallengeWonMessage`, `ChallengeLostMessage` and `grantExperience` event.