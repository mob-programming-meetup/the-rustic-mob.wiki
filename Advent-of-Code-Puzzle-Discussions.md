# Day 3

* Ideas for counting:
  * **Dimitry**
    * `Vec` of counters, each counter is responsible for a column, Counters are fed line-wise.
  * **Henning**
    * Shell around `Vec` of counters: `counter_manager`.
    * Maybe initialize counter with column index.
    * Just have an accumulator which is a `Vec` of values, iterate over each line of input, process left-to-right of each line. No struct, just functions.
  * **Koushik**
    * Have a function that returns the number of samples for which a certain bit/digit/column is set.
  * How do we make a number from the counts?