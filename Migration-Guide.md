A guide on how to migrate from Champions : RotN edition or Champions to Roid's Champions

## Both Editions

### Read changelog for extra configuration options

### Regenerate config/champions/affixes.json.
The new format uses the affix id IN UPPERCASE as a key and the old affix config as value. Do note that the fields "affix" and "enabled" are removed. The first is substituted by the key, the second by setting tier to [insert big value]

### Champion names/prefix/suffix
To allow localization, they are now set in a lang file. The lang keys are champions.prefix.[index] and champions.suffix.[index]. You should replace your list in the config with a lang file (loaded with a resource loader) containing champions.suffix.[index] with index starting at 25 and update the number of names to pool accordingly.

## RotN Edition only
By default, the IMob requirement (removed in RotN edition) is on. For RotN parity, set ```Peaceful Mobs as Champions``` to true
