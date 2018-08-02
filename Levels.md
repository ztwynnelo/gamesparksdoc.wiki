The current implementation of level is as follows:

It's initiated in the very beginning in the RegistrationRequest (cloud code) with the following lines:
`        Spark.getPlayer().setScriptData("exp", 0);
        Spark.getPlayer().setScriptData("level", 1);
        Spark.getPlayer().setScriptData("stars", 0);
        Spark.getPlayer().setScriptData("rank", 25);
`