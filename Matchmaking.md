Our current matchmaking is very simple and is based on GameSparks' Hearthstone example: https://docs.gamesparks.com/tutorials/multiplayer/hearthstone-example/

# Rank

Rank 1 is the highest, and rank 25 is the lowest.
Each player, upon registration, is assigned rank 25 and 0 stars.
Each time a player wins a match, they gain 1 star. When they have 5 stars, their rank goes up by 1, i.e., to rank 24. Each time a player loses a match, they lose 1 star. When they have 0 stars, their rank goes down by 1. But they can't go below rank 25.

# Match and Challenge
GameSparks uses the concept of a match and a challenge to organize MM. You can edit these easily in the GameSparks dashboard under Configurator -> Multiplayer -> Challenges / Matches.

Currently, within GameSparks, this is the flow of a simple matchmaking:
1. Player 1 presses "Find Match" --> Player 1 is put in the matchmaking queue
2. Player 2 presses "Find Match" --> Player 2 is put in the matchmaking queue
3. If Player 1 and Player 2 are within each other's skill level, they will be matched up. Otherwise, time will go on and the threshold for a match will be increased. (You can set these numbers easily in GS Dashboard in _Matches_)
4. Assume P1 and P2 are matched up, a _MatchFoundMessage_ will be sent to both P1 and P2.
5. Within Cloud Code, P1 will create a challenge request and send it to P2. (See _MatchFoundMessage_ under User Messages)
6. Within Cloud Code, P2 will receive a _ChallengeIssuedMessage_ and P2 will automatically accept it. (See _ChallengeIssuedMessages_ under User Messages)
7. The Challenge will now be put in the state of _RUNNING_.
8. Call _DeclareWinner_ in Unity to call _emitChallengeWon_ event in Cloud Code. This will end the challenge and a winner and a loser will be announced.
9. The loser will receive _ChallengeLostMessage_ and the winner will receive _ChallengeWonMessage_. Both will run _processRank_ module in Cloud Code.

# Matchmaking Algorithm
Currently, we are only matching based on level. In future versions, we hope to use rank to further refine the matchmaking algo.

The default matchmaking time is 60 seconds. If it fails after that period of time, it will return a _MatchNotFound_ message.

# Usage
Import MatchMakingManager.cs.

Everything is self-explanatory and in the comments.