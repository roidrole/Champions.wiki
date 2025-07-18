# Overview
Allows extra control over properties via CraftTweaker and GameStages.

File Contents :
- CraftTweaker API
- Custom Affixes
- IAffix
- Affix-specific config
- Old API

# CraftTweaker API
API recommended for use in versions 1.1.0.0 and later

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

# Custom Affixes
**This part is for the CraftTweaker way to generate affixes. If you are a mod dev, look at Custom-Affixes**

The way to generate affixes is quite similar to ContentTweaker's item generation. It uses a builder which can be used to set the desired properties before registering.


## Import :
```ZenScript
import mods.champion.AffixBuilder;
```

There is only one static method, the one for creating a new affix and returns it : 
```ZenScript
AffixBuilder myAffix = AffixBuilder.createAffix(identifier as string, category as string, @Optional tier as int);
```
The accepted categories are "attack", "defense" and "cc"

With this AffixFactory (really an AffixRepresentation), you can set the following parameters : 

Note that CTChampionEventHandler\<Event\> is a ```function(entity as EntityLiving, chp as IChampionship, event as Event)```, where Event is replaced by any Event type. 

The Event here aren't CT events for Java reasons, but should be functionally equivalent. They are all in the package mods.champion.events

| Method          | Parameter                                              | Description                                                                                                                |
|-----------------|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| onInitialSpawn  | function(entity as EntityLiving, chp as IChampionship) | Called when the affix is applied to the entity. Used for, as an example, custom entity tasks.                              |
| onJoinWorld     | CTChampionEventHandler\<JoinWorldEvent\>               |                                                                                                                            |
| onUpdate        | CTChampionEventHandler\<LivingEvent\>                  | Called every tick                                                                                                          |
| onAttack        | CTChampionEventHandler\<AttackEvent\>                  | Called during a LivingAttackEvent if this champion is attacking                                                            |
| onAttacked      | CTChampionEventHandler\<AttackEvent\>                  | Called during a LivingAttackEvent if this champion is the target                                                           |
| onHurt          | CTChampionEventHandler\<HurtEvent\>                    |
| onHealed        | CTChampionEventHandler\<HealEvent\>                    |
| onDamaged       | CTChampionEventHandler\<DamageEvent\>                  |
| onDeath         | CTChampionEventHandler\<DeathEvent\>                   |
| onKnockback     | CTChampionEventHandler\<KnockBackEvent\>               |                                                                                               
| canApply        | function(entity as EntityLiving) as bool               | Is run before the first time an entity obtains this affix (result is cached). Returns if this entity is allowed this affix |
| compatibleWith  | function(affix IAffix) as bool                         | Run once on startup with every other IAffix (cached result). Prevents incompatible affixes from being applied to mobs      |


And don't forget to!
```ZenScript
m̀yAffix.register();
```
And to set a localisation entry for champions.affix.[your_identifier_lowercase]

# IAffix Class
## Import :
```ZenScript
import mods.champion.IAffix;
```
Static Methods:

| Method   | Parameter            | Description                         |
|----------|----------------------|-------------------------------------|
| getAffix | ordinal as int       | Gets an affix by internal number id |
| getAffix | identifier as string | Gets an affix by identifier         |

Instance methods : 

| Method                    | Parameters | Description                                                        |
|---------------------------|------------|--------------------------------------------------------------------|
| getIdentifier             | None       | Get the identifier of this IAffix                                  |
| getTier                   | None       | returns the tier of this affix                                     |
| getCategory               | None       | Returns a category string. Values are "attack", "defense" and "cc" |
# Affix-specific config

## Infested

### Import : 
```ZenScript
import mods.champion.affixes.AffixInfested;
```

| Methods                | Parameters                                               | Description                                                    |
|------------------------|----------------------------------------------------------|----------------------------------------------------------------|
| addParasiteOverride    | host as IEntityDefinition, parasite as IEntityDefinition | The specified host will have the specified parasite            |
| removeParasiteOverride | host as IEntityDefinition                                | The specified host will have silverfish as parasite            |
| setDefaultParasite     | parasite as IEntityDefinition                            | Sets the default parasite mobs will use. Default is silverfish |
If using any of these methods, you will want to add the parasites to config/champions/affix.json (or regenerate by deleting the file)

# Old API
API that was in Champions before v.1.1.0.0 kept for backward-compatibility sake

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