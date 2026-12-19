# Data structures and algorithms in C++

[Binary search](0704-binary-search/0704-binary-search.cpp) takes an ascending array and returns a matching index, or -1 when absent. Each comparison eliminates half the remaining range. Time O(log n), extra space O(1).

Run the regression tests with `g++ -std=c++17 -Wall -Wextra -Werror test.cpp -o test && ./test`.
