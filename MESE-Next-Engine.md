TODO: add more info & examples

```sh
./mese init 8 modern > game1 # initialize a 8-player game
./mese init 8 modern | ./mese alloc | ./mese alloc | ./mese alloc > game1 # initialize a 8-player game with 3 periods (quarters)
./mese print_player 0 < game1 # output the first player's report (in JSON format)
./mese submit 5 2 65 500 3000 15000 10000 < game1 > game1 # submit the sixth player's P2 decision (game starts from P2)
./mese close < game1 > game1 # close the current period
```