# Configure
Open the project settings and select the Newgrounds tab. Fill in your app ID and secret. (These have to be entered by every user who works on the project, since they're stored in an .env file)

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/634648b6-5dc4-48ae-8f95-44a708ebd9d1" />

-----
Now you can import the IDs of your medals by clicking the import button on the same page. Reload project to ensure things get loaded correctly.


# Unlock Medal
```gdscript
# You can also just enter the medal ID manually
await NG.medal_unlock(NewgroundsIds.MedalId.medal_name);
# Medal is unlocked now
```

# Submit score
```gdscript
# Submit score
await NG.scoreboard_submit(NewgroundsIds.ScoreboardId.scoreboard_name, 1000);
# Submit time
await NG.scoreboard_submit_time(NewgroundsIds.ScoreboardId.scoreboard_name, 10000); # 10 seconds
```




