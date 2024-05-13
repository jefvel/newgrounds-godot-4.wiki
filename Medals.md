# Unlocking Using GDScript
The simplest way to unlock a medal is using the following code
```gdscript
await NG.medal_unlock(NewgroundsIds.MedalId.medal_name);
# Medal is unlocked now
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