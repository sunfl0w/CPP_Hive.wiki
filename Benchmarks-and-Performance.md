# Benchmarks and Performance

System specifications: CPU: Ryzen 5 2600 @ 4.05GHz; RAM: 2*8GB @ 3400MHz.  
Java: OpenJDK11  
C++: gcc 9.2.0 (-O3 and -static)  

### GetPossibleMoves() benchmark:
GetPossibleMoves() will be called on random game states until time runs out. 
The benchmark is not 100% the same in the two implementations. Take all results with a huge grain of salt.  
Time to run: 10s.  

Java socha(v20.2.2)====> ~2.350 times.  
C++ CPP_Hive(v0.2)===> ~6.200 times. Over two times faster than socha.  
C++ CPP_Hive(v0.3)==> ~24.000 times. Over ten times faster than socha.  
C++ CPP_Hive(v0.4)=> ~127.000 times. Over 50 times faster than socha!