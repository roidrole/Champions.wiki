# Overview
Documentation for adding custom Affixes to the game

You can see the scripts used in testing [here](https://github.com/roidrole/Champions/tree/1.12.x/run/scripts)

## Functionality

### Events
Under the hood, affixes hook into and perform actions based on [events](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/).

Champions, by default, hook into a few of these events. Here is a list : 
- ```onInitialSpawn(EntityLiving entity, IChampionship cap);``` : a custom 'event' 'fired' when the capability is added to the entity
- ```onJoinWorld(EntityLiving entity, IChampionship cap, EntityJoinWorldEvent evt);``` : Fired when the entity is spawned. Also where you can add AI tasks with ```entity.tasks.addTask(int priority, EntityAIBase (or a class extending it!) task);```
- ```onUpdate(EntityLiving entity, IChampionship cap, LivingEvent.LivingUpdateEvent evt);```
- ```onAttack(EntityLiving entity, IChampionship cap, LivingAttackEvent evt);``` - 'fired' only when the LivingAttackEvent has this entity as attacker
- ```onAttacked(EntityLiving entity, IChampionship cap, LivingAttackEvent evt);``` - 'fired' only when the LivingAttackEvent has this entity as target
- ```onHurt(EntityLiving entity, IChampionship cap, LivingHurtEvent evt);```
- ```onHealed(EntityLiving entity, IChampionship cap, LivingHealEvent evt);```
- ```onDamaged(EntityLiving entity, IChampionship cap, LivingDamageEvent evt);```
- ```onDeath(EntityLiving entity, IChampionship cap, LivingDeathEvent evt);```
- ```onKnockback(EntityLiving entity, IChampionship cap, LivingKnockBackEvent evt);```

Extra notes : 
- For all events, the entity parameter is the champion entity, the cap is always the capability of this champion.
- onAttack(ed) - get the target from event.getEntityLiving, the attacker from event.getSource.getTrueSource with the appropriate instanceOf checks.
- You can choose between extending AffixBase and registering manually through EnumHelper.addEnum or creating a new AffixBuilder and editing public fields, calling register() once done.

### Storage
Your affix may need persistent data. It will be stored in the mob'S NBT data. They are stored inside the Championship capability. 

The class responsible for this is champions/common/affix/core/AffixNBT

You can get a NBT storage by running ```AffixNBT.getData(cap, this.getIdentifier(), [Whatever type you want].class);```. To save it to the entity's NBT, run ```AffixNBTObj.saveData(EntityLiving living)```

Here are the default supported NBT wrappers and methods for getting the actual value. You can only have one of each type : 

| Type    | Wrapper          | key   |
|---------|------------------|-------|
| Integer | AffixNBT.Integer | num   |
| Boolean | AffixNBT.Boolean | mode  |
| String  | AffixNBT.Text    | text  |

You can also make custom NBT types. Just extend AffixNBT and implement readFromNBT and writeToNBT. Examples can be found in AffixNBT