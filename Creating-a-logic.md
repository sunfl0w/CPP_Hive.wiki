# Creating a logic

A logic may be coded in the file ```HiveLogic.cpp``` located in ```CPP_Hive/src/ai/*```.
Most information about the current GameState can be accessed here. A few useful methods for writing a logic will be added at a later date.

### Stuff to keep in mind

CPP_Hive allows you to have full access to everything. I probably don't need to say that with great power comes great responsibility. If you mess something up, which is not that hard, your program will do more or less funny stuff. I have warned you. Good luck debugging those errors.

Also look into the ```Starter.cpp``` for running benchmarks. Sometimes I have the benchmark enabled in there and the rest disabled. Then the client won't be able to play. So I highly advise you to look in there.