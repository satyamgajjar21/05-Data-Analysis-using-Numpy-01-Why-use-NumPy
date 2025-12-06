# Speed Comparison Python Lists vs NumPy Arrays

## Overview
This project compares execution time and efficiency between Python list operations and NumPy array operations. It performs element wise addition using both methods and prints the time taken for each approach. The results clearly show the performance benefit of vectorized NumPy operations.

## Python Lists Example
The following code creates two large Python lists and adds them using a list comprehension. It also prints the first ten results and the total time taken.

```python
import numpy as np
import time

size = 1_000_000

l1 = list(range(size))
l2 = list(range(size))

start = time.time()
add = [x + y for x, y in zip(l1, l2)]
end = time.time()
print(add[0 10])

print(end - start)
