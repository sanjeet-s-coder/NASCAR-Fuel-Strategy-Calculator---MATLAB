# NASCAR Fuel Strategy Calculator

A MATLAB program that works out whether a race car can reach the finish on the fuel it has, or needs a pit stop.

## What you enter

- Current lap and total laps
- Tank capacity and current fuel, in gallons
- Average fuel used per lap

## What you get

- Whether you need to pit
- The last lap you can reach before pitting
- How much more fuel you need to finish, and a note if that takes more than one stop

## Example

At lap 50 of 100, with 5 gallons in an 18-gallon tank and 1 gallon used per lap:

```
STATUS: Fuel will run out before the race ends!

You can complete 5 more laps before pitting.
Laps remaining after fuel runs out: 45

Fuel needed at pit stop: 45.00 gallons
Note: this is more than the tank can take, so more than one stop is needed.
Recommended pit stop lap: 55
```

## Run

Open `FuelStrategyCalculator_Final.m` in MATLAB and press Run. It also runs in GNU Octave.

## How it works

The program checks each input, then burns fuel one lap at a time until the race ends or the tank can't cover another lap.

## Limits

It assumes the same fuel use on every lap. It doesn't account for cautions, fuel saving, tire wear or time lost in the pits.
