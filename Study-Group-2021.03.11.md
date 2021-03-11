# Study Group Notes

## Concurrency vs Parallelism

### Why is parallelism more simple than concurrency? 

My opinion is that parallelism is more simple that concurrency because parallelism typically reduces sharing of state in order to split up the work to be completed in a shorter amount of wall-clock time. Concurrency however is intentionally sharing of state to allow progress toward some goal. 5 people doing something together has more over head than 5 people doing 5 separate parts. 

# Follow-up (Homework)

- [x] Implement GreyCode in TLA+ (without the action variables)
- [x] Send study group the [Rob Pike - concurrency is not parallelism talk](https://www.youtube.com/watch?v=oV9rvDllKEg)
- [x] Hyperbook Section 2.7, Question 2.2?

### *Question 2.2* 
> Use the propositional operators => and ^ to write a next-state action that yields 
> another equivalent specification of the one-bit clock. How many other next-state 
> actions can you find that also produce equivalent specifications?

[answer](https://github.com/JeremyLWright/specs/blob/26697b077183afe96e689b0578d5107ca9e4d60a/algorithm/OBC/OneBitClock.tla#L15)
The conjunction is used (instead of disjunction) because this is "math" not a block of if-else. It's more similar to a state machine with multiple indetermine paths. The Path is "enabled" if the left-hand side of the implication is true. Thus the following 

```tla
Next3 == 
    /\ b = 0 => b' = 1
    /\ b = 1 => b' = 0
```

with b is 0 "renders" to 

```tla
Next3 == 
    /\ TRUE => b' = 1
    /\ FALSE => b' = 0
```

b' thus has a single "next" value so the equation is true. If both implications were true, then b' would have to have two simultaneous values in the next state. This is inconsistent. 