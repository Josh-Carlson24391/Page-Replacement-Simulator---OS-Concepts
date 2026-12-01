# Page Replacement Simulator for LRU, LFU, 1-bit Clock, and FIFO

## Overview
Included in this repo is the makefile, along with the C++ source files necessary to compile the Page Replacement Simulator.
The Page Replacement Simulator is a short program which simulates 4 different page replacement algorithms on a simulated page table.

The user supplies a linux command and options, along with the desired program options (listed below). The program will trace each assembly instruction executed by the
Linux utility, and for each it will extract the physical memory address from RAM, and store it in the simulated page table.

For each instruction, the simulation will consult the simulated page table for the desired instruction, if it is not found, it will call one of the sample page replacement
algorithms listed above, and simulate the page replacement policy on the simulated page table. The program counts the number of page faults, the percentage of accesses
that resulted in a page fault, the total memory accesses, and the total page allocations, and prints a summary at the end of execution.

## Program Options

-q : Quiet mode, prints the end summary and nothing else

-p [fifo, lru, lfu, clock] : Policy Flag, allows the user to choose one of the following page replacement policies to simulate: fifo, lru, lfu, and clock.

-v : Verbose Mode, prints each memory access along with the number of memory references and page faults, in addition to the end summary

-n : Max Pages in Page Table, allows the user to manually chose the max size of the page table (integer value)

-d : Debug Mode, when active, it will print every single memory access, along with the entire page table for each, allowing the user to trace each replacement algorithm

Default: By default, the program will print the end summary, along with each memory access that switches the current page.

## Included PDF
Attached to the repo is a PDF file containing two graphs, which show the trend in the number of page faults for each algorithm as the max page table size is increased.
It shows this analysis for two separate Linux utilities: ls and cal.

