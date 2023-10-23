# Chapter 5

Lecture Notes:
1. ~~[10/16](10-16n)~~ (No notes recorded)
2. [10/18](10-18n) Mostly Semaphores, Some Semaphore Content
3. [10/20](10-20n) POSIX Semaphor Implementation
4. [10/23](10-23n) More Semiphores

Sub-Sections:
1. [Background/Intro](5-1) Introduces the fundemental "problem" w/ synchronizing processe.
2. [Critical Section](5-2) Explains the "sections" of a process, and clarifies the terminology "critical section" among others.
3. [Peterson's Solution](5-3) An older solution to the problem.
4. [Hardware Support](5-4) How hardware and low-level implementation, specifically "atomic" instructions.
5. [Semaphors](5-5) Use of mutex and semaphores to solve the problem at a slightly higher level.

Homework Pointers and Notes:
1. [HW6 Notes](hw6.md)

## Key Concepts - 


## Key Words - 

- Critical Section
  - A region of "code" that can not be entered by more than 1 process at a time.
- Race Condition
  - When a system/processes behavior is dependent on the timing of uncontrollable events.
- Sections
  1. Entry
  2. Critical
  3. Exit
  4. Remainder
  <!-- Thanks sy! https://docs.google.com/presentation/d/1M7gvz3NQhUxUgm-X_k4ESh2cvnYNeB8eV8Hu3cDTQuw/edit#slide=id.g28fcd5ccef5_0_21 -->

