# Benchmarks and Performance

System specifications: CPU: Ryzen 5 2600 @ 4.05GHz; RAM: 2*8GB @ 3400MHz.  
Java: OpenJDK11  
C++: gcc 9.2.0 (-O3 and -static)  

### GetPossibleMoves() benchmark:
GetPossibleMoves() will be called on random game states until time runs out. 
The benchmark is not 100% the same in the two implementations. Take all results with a huge grain of salt.  
Time to run: 10s.  

![Chart not found](https://www.dropbox.com/s/odu39omow7unt52/GPM_Benchmark.png?dl=0)