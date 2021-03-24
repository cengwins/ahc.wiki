# Distributed Snapshot

## Chandy-Lamport Algorithm

### Introduction

### Algorithm

Present the algorithm, not the source code!

```ruby
class ControlledFlooding(ComponentModel):
   Implements: BlindFlooding Instance: cf
   Uses: LinkLayerBroadcast Instance: lbc
   Events: Init, MessageFromTop, MessageFromBottom Needs:

   OnInit: () do 
   
   OnMessageFromBottom: ( m ) do
      Trigger lbc.Broadcast ( m )
   OnMessageFromTop: ( m ) do
      Trigger lbc.Broadcast ( m )
```

### Description of the Algorithm

If possible, provide a figure that explains the algorithm and provide a clear description of the algorithm.

### Complexity

Describe the message, bit, time, and space complexity if adequate 

This is the algorithm...

## Lai Yang Algorithm
