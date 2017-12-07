Welcome to the ParallelFileSearching wiki!

Moved from http://parallelfilesearch.codeplex.com/

Name of project is "Parallel File Searching"

This project search the file in given directory in parallel way. It showed the best performance on multi-core computer.

It is ever best implementation of RECURSIVE DECOMPOSITION / Dynamic Task Parallelism Pattern which is explained in Microsoft Pattern book. The implementation which is mentioned in that book is about QuickSort algorithm.

This application is written for Microsoft Parallel Programmers with Framework 4.0.
Developed in Microsoft Framework 4.0 Task Parallel Library.
Using methods Task.Factory.StartNew()
Parallel.ForEach 

ConcurrentBag

The performance of this application is depend on Concurrent Collections ConcurrentBag speed. if we found many items to add inn ConcurrentBag then the speed is slow if we found little files then the speed is outstanding.