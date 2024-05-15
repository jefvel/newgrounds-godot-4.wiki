# Simple Save/Load

The simplest way to save and load data is to use the `cloudsave_set_data` and `cloudsave_get_data` methods

```gdscript
# Our example save data
var data = {
  "test": 1234,
  "another": true
};

# Save the serialized string into saveslot 1.
await NG.cloudsave_set_data(1, var_to_str(data))

data = null;

# Get the data as a string from save slot 1
var loaded = await NG.cloudsave_get_data(1);

# Turn the string back into our object
data = str_to_var(loaded);

print(data.test) # 1234
```

# Saving/Loading using `NGCloudSave`

A more automated way is possible using `NGCloudSave`. First, create a node with a script attached.
Add the node to the group `CloudSave`, and add this script to it:

```gdscript
var test_text = ""
var test_number = 1;

# The properties returned by `_cloud_save` will be restored when loading the save
func _cloud_save():
  return {
    "test_text": test_text,
    "test_number": test_number,
  }
```

Now, you can call `NGCloudSave.save_game()` and `NGCloudSave.load_game()` to store/load the properties defined in the script.

For it to work, it's important that the node has the same path when loading/saving. Therefore it could be good to add the save object as an autoload script.