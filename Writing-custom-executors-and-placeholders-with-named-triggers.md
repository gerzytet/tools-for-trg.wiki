Using REGISTEREXECUTORS and REGISTERPLACEHOLDERS, you can turn your named triggers into custom executors and placeholders.

## Getting started

1. Download [REGISTEREXECUTORS.js](https://github.com/gerzytet/tools-for-trg/blob/master/%23REGISTEREXECUTORS/1.0/REGISTEREXECUTORS.js) and [REGISTERPLACEHOLDERS.js](https://github.com/gerzytet/tools-for-trg/blob/master/%23REGISTERPLACEHOLDERS/1.0/REGISTERPLACEHOLDERS.js) to your `Executor` folder
2. Choose the named trigger you want to convert.  If you need help creating one, see the [wiki page on named triggers](https://github.com/TriggerReactor/TriggerReactor/wiki/Named-Trigger).  **The name of the named trigger will become the name of the custom executor/placeholder**
3. Create a new custom trigger using the `onStart` trigger.  You will use this trigger to register the executors and placeholders each time the server starts.
4. Put this code inside the trigger:
```
SYNC
#REGISTEREXECUTORS "myexecutor"
#REGISTERPLACEHOLDERS "myplaceholder"
ENDSYNC
```
replace "myexecutor" and "myplaceholder" with the names of the named triggers you want to register.
You can register multiple executors/placeholders by providing multiple strings:
`#REGISTEREXECUTORS "myexecutor", "myotherexecutor"`
5. `onStart` triggers only activate when the plugin first loads.  Use `/reload confirm` or `/restart` to register the executors and placeholders.

