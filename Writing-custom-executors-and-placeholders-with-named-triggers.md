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

## Basic Usage

Custom executors/placeholders made from named triggers can be used just like any other placeholder/executor.
```
#myexecutor
$myplaceholder
```
* If you are using TriggerReactor 3.0 or above, executor/placeholder names are not case sensitive.
* The associated named trigger will be run in sync mode
* don't use them inside of onStart custom triggers.  It is not guaranteed that the registration process will complete before your trigger runs, resulting in "executor not found" errors.
* running #STOP inside of the executor/placeholder will only stop the executor/placeholder, not the trigger using it.

## Arguments

The biggest advantage of executors/placeholders is that you can call them with arguments:
```
a = 1
b = 23
#CALL "dothestuff"

//turns into...

#dothestuff 1, 23
```

All the arguments that you pass into the executor/placeholder will be packaged into an array called args.  This is the same concept as args in a command trigger.
```
#dothestuff 1, 23 
```
In this example, args[0] is 1 and args[1] is 23.
dothestuff.trg could be defined like this:
```
#MESSAGE args[0] + args[1]
```

## return values
The return value of a placeholder is its result.
```
name = $playername // return value could be "gerzytet"
```

To create a return value for your placeholder, assign it to the variable `return`
`isadmin.trg:`
```
IF $isop || $haspermission:"owner"
  return = true
  #STOP
ENDIF
return = false
```
```
IF $isadmin
  #MESSAGE "welcome back $playername"
ENDIF
```
Whatever value is in the return variable when the trigger stops becomes the return value of the placeholder.  If you don't set the return variable, the return value is null.
**Only set return values for placeholders**.  If you need a return value, always use a placeholder.