Scripts allow the user use a set of commands that can alter the starting state after `Reset`. This can be used to set resources/cooldowns/buffs & debuffs to simulate reopeners from a certain stage of a fight.

## Supported commands

### `combat` `<boolean>`

`combat true` simply puts you in combat (allowing the use of actions that can only be used when engaged in combat).

### `resource` `<resource_type>` `<value>`

Sets the specified `resource_type` to `value`. For the list of available resource types, check [here](https://github.com/Necroskillz/ffxiv-rotation-dojo/blob/master/src/features/combat/combatSlice.ts#L127-L177).

### `buff` `<status_id>` `<remaining_duration?>` `<stacks?>`

Applies a buff with the specified `status_id`. `remaining_duration` shouble be in seconds (e.g. `25.6`), if its not specified, the default for the particular status will be used. `stacks` is optional. You can check id of statuses in the status tooltip.

### `debuff` `<status_id>` `<remaining_duration?>` `<stacks?>`

Applies a debuff with the specified `status_id`. `remaining_duration` shouble be in seconds (e.g. `25.6`), if its not specified, the default for the particular status will be used. `stacks` is optional. You can check id of statuses in the status tooltip.

### `cooldown` `<action_id>` `<remaining_time>`

Puts the specified action on cooldown. To put gcd use id of any gdc action with no extra cooldown. You can check id of actions in the action tooltip.

### `combo` `<action_id>`

Sets a combo of `action_id`.

### `pet` `<name>`

Sets pet to specified name. Use for SNM.

### `pull_timer` `<value>`

Starts pull timer from specified `value` (in seconds).

### `skill_speed` `<value>`

Sets skill speed to specified `value`.

### `spell_speed` `<value>`

Sets spell speed to specified `value`.

### `party_size` `<value>`

Sets party size to specified `value`.

## Example

`RPR post HC2 reopener`

```
-- based on https://docs.google.com/spreadsheets/d/1vZarw6YpGzgVvIwSCdxWXj9rq6GYMhJIkZgSR3pZ0G8/edit#gid=806071409
skill_speed 436
spell_speed 400
party_size 8
pull_timer 2.49
combat true
resource soul 20
resource shroud 70
buff 2594
buff 2589 32.98
cooldown 24393 26.32
cooldown 24373 2.49
```
