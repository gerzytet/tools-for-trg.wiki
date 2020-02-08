*Current version: 1.0*

$array converts a list of items into an array
[Read about arrays on the trg wiki](https://github.com/wysohn/TriggerReactor/wiki/Array)

### Syntax
`$array : item : item2 : item3 : ...`

### Examples

Give the player each type of potion
```
types = $array:"normal":"splash":"lingering"
FOR type = types
    #GIVE $potion:type
ENDFOR
```
another method:
```
types = $array:"normal":"splash":"lingering"
FOR typenumber = 0:3
    #GIVE $potion:types[typenumber]
ENDFOR
```