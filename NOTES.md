First Run Through
- Grid mutation: per time mutation with low rate and weighted tile choices (no pipes for now) so levels stay mostly coherent
- Grid crossover: uniform crossover across interior tiles, keeping boundary columns and ground row intact
- Successor generation: elitism + tournament selection (two distinct strategies) and then breeding to refill the population 

Second Building 
- Implement stronger fitness functions for both encodings with solvability emphasis, balance/variety penalties, and engagement bonuses
- Added hybrid mutation and column crossover for grid w/structured initialization and pipe cleanup (adding pipe in)
- Implemented multi-strategy selection (elitism and roulette and tournament) w/random immigrants and richer pop init
