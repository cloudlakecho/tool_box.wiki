






### 14. How do you handle large datasets in Python that do not fit into memory?

Handling large datasets that do not fit into memory requires using tools and techniques designed for out-of-core computation:

    Dask: Allows for parallel computing and works with larger-than-memory datasets using a pandas-like syntax.
```
import dask.dataframe as dd
df = dd.read_csv('large_dataset.csv')
```

    PySpark: Enables distributed data processing, which is useful for handling large-scale data.
```
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName('data_processing').getOrCreate()
df = spark.read.csv('large_dataset.csv', header=True, inferSchema=True)
```

    Chunking with pandas: Read large datasets in chunks.
```
import pandas as pd
chunk_size = 10000
for chunk in pd.read_csv('large_dataset.csv', chunksize=chunk_size):
    process(chunk)  # Replace with your processing function
```
[Powered By ](https://www.datacamp.com/datalab) and from [Abid Ali Awan's post](https://www.datacamp.com/blog/top-21-data-engineering-interview-questions-and-answers)


### 15. How do you ensure your Python code is efficient and optimized for performance?

To ensure Python code is efficient and optimized for performance, consider the following practices:

    Profiling: Use profiling tools like cProfile, line_profiler, or memory_profiler to identify bottlenecks in your code.
```
import cProfile
cProfile.run('your_function()')
```

    Vectorization: Use numpy or pandas for vectorized operations instead of loops.
```
import numpy as np
data = np.array([1, 2, 3, 4, 5])
result = data * 2  # Vectorized operation
```

    Efficient data structures: Choose appropriate data structures (e.g., lists, sets, dictionaries) based on your use case.
```
data_dict = {'key1': 'value1', 'key2': 'value2'}  # Faster lookups compared to lists
```

    Parallel processing: Utilize multi-threading or multi-processing for tasks that can be parallelized.
```
from multiprocessing import Pool

def process_data(data_chunk):
    # Your processing logic here
    return processed_chunk
with Pool(processes=4) as pool:
    results = pool.map(process_data, data_chunks)
```

    Avoiding redundant computations: Cache results of expensive operations if they need to be reused.

```
from functools import lru_cache
  
@lru_cache(maxsize=None)
def expensive_computation(x):
    # Perform expensive computation
    return result
```