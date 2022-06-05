This wiki page contains the frequently asked questions.

## After saving and reopening a file, some of my `SURF` namelists disappear!

When saving, Blender removes unused datablocks. So if the `Blender Material` that exports a certain `SURF` namelist is not referenced by any `Blender Object` it is automatically purged. You can prevent its removal by setting the `Fake User` shield in the `Material Property` tab.

FIXME add screenshot