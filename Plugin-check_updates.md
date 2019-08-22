# Fonctionality :

```
./check_updates
Usage: ./check_updates [-w <warn_treshold>] [-c <crit_treshold>] [-security-update] [-update] [-y]
```

# Exemple :

#### Apply Security Updates
```
./check_updates -security-update
```

#### Apply Security Updates with no confirmation
```
./check_updates -security-update -y
```

#### Apply All Updates
```
./check_updates -update
```

#### Apply All Updates with no confirmation
```
./check_updates -update -y
```