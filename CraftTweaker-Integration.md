Allows extra control over properties via CraftTweaker and GameStages.

# New API
API recommended for use in versions 1.0.11.11 and later

## Import : 
```ZenScript
import mods.champion.Champions;
```
Note that the champion package does not have an "s". This is required for backwards-compatibility

## Champion Mob Stages
```ZenScript
Champions.addStage(String stage, string entity, @Optional int dimension);
Champions.addStage(String stage, int tier, @Optional int dimension);
```
Prevents a rank from being applied if the player doesn't have the given stage. 
Can filter by entity or tier.

## Rank Attributor
The function that Champion uses to create mobs. You can overwrite it by calling : 
```ZenScript
Champions.setRankAttributor(function(entity as IEntityLiving) as int);
```
The int returned should be the rank of this mob. Return 0 if they shouldn't be a champion. Calling this function overwrites GameStages integration, dimensions and per-rank chances

# Affix-specific

## Infested

### Import : 
```ZenScript
import mods.champion.affixes.Infested;
```

| Methods                | Parameters                                       | Description                                         |
|------------------------|--------------------------------------------------|-----------------------------------------------------|
| addParasiteOverride    | host as ILivingEntity, parasite as ILivingEntity | The specified host will have the specified parasite |
| removeParasiteOverride | host as ILivingEntity                            | The specified host will have silverfish as parasite |

# Old API
API that was in Champions before v.1.0.11.11 kept for backward-compatibility sake

## Champion Mob Stages
`mods.champions.addStage(String stage, String entity)`
This adds the specified stage to the specified entity. When a mob is spawned and being considered for championship, nearby players will be checked to see if they have all of the required stages for that mob. If no players that meet this requirement is found, that mob will not become a champion.

`mods.champions.addStage(String stage, String entity, int dimension)`
Same as above, except that this one is dimension-specific. This setting will override anything listed in the above global stages if a valid dimension is found.

# Champion Tier Stages
`mods.champions.addTierStage(String stage, int tier)`
This adds the specified stage to the specified tier. When a champion is spawned and generating its rank, nearby players will be checked to see if they have all of the required stages for that rank's tier. If no players that meet this requirement is found, the champion will not spawn with that rank or anything above it.

`mods.champions.addTierStage(String stage, int tier, int dimension)`
Same as above, except that this one is dimension-specific. This setting will override anything listed in the above global stages if a valid dimension is found.