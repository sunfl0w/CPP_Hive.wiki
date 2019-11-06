# Benchmarks and Performance (Attention! Benchmark has to be redone. I did an oopsie)

System specifications: CPU: Ryzen 5 2600 @ 4.05GHz; RAM: 2*8GB @ 3400MHz.  
Java: OpenJDK11  
C++: gcc 9.2.0 (Ofast and static)  

### GetPossibleMoves() benchmark:
GetPossibleMoves() will be called on random game states until time runs out.  
Time to run: 10s.  
Java(v20.2.2):-----478.714 times.  
C++(v0.1):--------5.148.558 times. Over 10 times faster!  