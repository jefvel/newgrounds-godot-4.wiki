## Configure
Open the project settings and scroll down to the Newgrounds.io section. Then add your App ID and AES-128 key

<img width="512" alt="Godot Project Settings" src="https://github.com/jefvel/newgrounds-godot-4/assets/494817/585a3f97-d9d2-48db-9fcb-bf53c0f45419" >

-----
Now you can import the IDs of your medals and scoreboards through the menu bar:

<img width="512" alt="Import Newgrounds medals and scoreboards menu item" src="https://github.com/jefvel/newgrounds-godot-4/assets/494817/55ecda05-df4c-4d3d-b4ba-cf5500f8794d">


## Unlock Medal
```gdscript
# You can also just enter the medal ID manually
await NG.medal_unlock(NewgroundsIds.MedalId.medal_name);
# Medal is unlocked now
```

## Submit score
```gdscript
# Submit score
await NG.scoreboard_submit(NewgroundsIds.ScoreboardId.scoreboard_name, 1000);
# Submit time
await NG.scoreboard_submit_time(NewgroundsIds.ScoreboardId.scoreboard_name, 60.4);
```




