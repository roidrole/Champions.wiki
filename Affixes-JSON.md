# Overview
The **affixes.json** file is generated automatically when loading up Champions for the first time. It is located in the **config/champions** folder. This page will provide detailed explanations about the properties of the json objects.

# JSON Fields
## Key

The keys of affixes.json are affix identifiers. Most of the time, it is the affix name IN UPPERCASE

## Entity Blacklist
`"entityBlacklist": <string list of names>`

The **entityBlacklist** field holds a list of entity names, given in **modid:name** format, that cannot spawn with this affix.

## Always On Entity
`"alwaysOnEntity": <string list of names>`

The **alwaysOnEntity** field holds a list of entity names, given in **modid:name** format, that will always spawn with this affix.

## Tier
`"tier": <integer>`

The **tier** field holds an integer number. This number determines the minimal tier requirement. Set to a number higher than the max tier to disable the affix (default max is 4).

# Example

```
DAMPENING : {
    "entityBlacklist": ["minecraft:spider", "minecraft:zombie"],
    "alwaysOnEntity": ["minecraft:ghast"],
    "tier": 3
}
```
From this configuration, the Dampening affix will always appear on Ghasts that are tier 3 or above and never on any Spiders or Zombies.