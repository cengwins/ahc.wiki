# Distributed Snapshot

## Chandy-Lamport Algorithm

- [ ] Write the introduction
- [ ] Present the algorithm 
- [ ] Describe the algorithm and illustrate
- [ ] Discuss complexity
- [ ] Describe the code
- [ ] Present benchmark results, discussion
- [ ] Conclusion
- [ ] References


### Introduction and Background

:+1: Do not forget to cite.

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

### Code

If something significant is coded, please indicate them and present them clearly. 

### Experimentation, Results, Discussions

### Conclusions

### References


## Lai Yang Algorithm
