# Unlocking Using GDScript
The simplest way to unlock a medal is using the following code
```gdscript
await NG.medal_unlock(NewgroundsIds.MedalId.medal_name);
# Medal is unlocked now
```

# Listen to medal unlocks
If you want to detect whenever a medal is unlocked, you can listen to the signal `NG.on_medal_unlocked`:

```gdscript
NG.on_medal_unlocked.connect(_medal_unlock)

func _medal_unlock(medal_id:int):
  var medal = NG.get_medal_resource(medal_id)
  print("Unlocked medal %s with ID %s" % [medal.name, medal_id])
```

# NewgroundsMedalUnlocker

The `NewgroundsMedalUnlocker` node is used for easily keeping track if a player has unlocked a certain medal.
Simply add the node, and select which medal it should track. You can then check the `unlocked` property on the node, or connect to its `on_unlocked` signal.

```gdscript
func _ready():
  if $NewgroundsMedalUnlocker.unlocked:
    print("Medal is already unlocked")
  $NewgroundsMedalUnlocker.on_unlocked.connect(_on_unlock)

func _on_unlock(m: MedalResource):
  print("Medal %s was just unlocked!" % m.name)
```

# Checking if medal is unlocked using code

To see if an medal is unlocked, you can use `NG.medal_is_unlocked(medal_id)`:

```gdscript
var is_unlocked = NG.medal_is_unlocked(medal_id);
```