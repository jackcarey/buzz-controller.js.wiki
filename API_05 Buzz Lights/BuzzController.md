The interface for the `BuzzController` class extends the `Controller` to add the functions below. 

## setLights()

```
BuzzController.setLights(0b0000);
```
Uses a 4 bit binary number (0-15) to represent the state of each light from P1 to P4 as each column.

**Examples:**

- All on: `BuzzController.setLights(0b1111)`
- All off: `BuzzController.setLights(0b0000)`
- P1 on only: `BuzzController.setLights(0b1000)`
- P2 on only: `BuzzController.setLights(0b0100)`
- P1 and P2 on: `BuzzController.setLights(0b1100)`

## animateLights()

set states over time using finite or infinite pattern

```
// infinitely flash all controllers with 500ms between states
BuzzController.animateLights([[0b1111,500],[0b0000,500]],true)
```
This function accepts two parameters:

1. An array of pairs where the first item is the light states and the second is the number of milliseconds to stay in that state.
2. Whether or not this pattern should run indefinitely. Default: false.

## transformLights()

TODO: set states using a function

## lightPreset()

Some useful presets can be triggered by passing the name to this function.

```
BuzzController.lightPreset("walk")
```

- **on** - turn all lights on
- **off** - turn all lights off
- **flash** - flash all lights indefinitely with 300ms period.
- **walk** - turn on each light in turn with 200ms period. Indefinite. 