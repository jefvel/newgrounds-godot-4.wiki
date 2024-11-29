# Submit a Score

```gdscript
var scoreboard_id = NewgroundsIds.ScoreboardId.scoreboard_name; # Can just be the ID number you from the API settings

await NG.scoreboard_submit(scoreboard_id, value)
print("Score submitted!")

# You can also submit times in seconds
await NG.scoreboard_submit_time(scoreboard_id, seconds)
print("Time submitted!")
```

# Load Scores
Here's a snippet that loads the top 10 players in a scoreboard, and then prints their info

```gdscript
var limit = 10;
var scores = await NG.scoreboard_get_scores(scoreboard_id, limit)
for score in scores:
  print("user %s has the score %s" % [score.user.name, score.formatted_value])
```