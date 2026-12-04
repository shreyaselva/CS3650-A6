# Threaded Merge Sort Experiments


## Host 1: Khoury Servers

- CPU:Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz 
- Cores:24
- Cache size (if known):L1d 32K, L1i 32K, L2 1024K, L3 16896K
- RAM:156 GiB 
- Storage (if known):6.0 GB 
- OS: Rocky Linux 8.10

### Input data

My data set is 100,000,000 integers large, which I created using "./numbers 1 100000000 > /tmp/big.txt " in the terminal. 
It took msort 24.83 seconds to sort it, and about 1068 processes were running before experiments (`ps aux | wc -l`). 

### Experiments

*Replace X, Y, Z with the number of threads used in each experiment set.*

#### 1 Threads

Command used to run experiment: 'MSORT_THREADS=1 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 26.412437 seconds
2. 26.375985 seconds
3. 26.645303 seconds
4. 26.745825 seconds

#### 2 Threads

Command used to run experiment: `MSORT_THREADS=2 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 13.926808 seconds
2. 13.761282 seconds
3. 14.201444 seconds
4. 13.969453 seconds

#### 4 Threads

Command used to run experiment: 'MSORT_THREADS=4 ./tmsort /tmp/big.txt > /dev/null`

Sorting portion timings:

1. 8.134286 seconds
2. 7.895182 seconds
3. 7.941494 seconds
4. 7.873753 seconds

#### 8 Threads

Command used to run experiment: 'MSORT_THREADS=8 ./tmsort /tmp/big.txt > /dev/null`

Sorting portion timings:

1. 6.158877 seconds
2. 5.041232 seconds
3. 5.369739 seconds
4. 5.178879 seconds

#### 12 Threads

Command used to run experiment: 'MSORT_THREADS=12 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 4.956711 seconds
2. 5.136339 seconds
3. 5.052933 seconds
4. 4.913353 seconds

#### 24 Threads

Command used to run experiment: 'MSORT_THREADS=24 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.814725 seconds
2. 3.840590 seconds
3. 3.823888 seconds
4. 3.844628 seconds

#### 48 Threads

Command used to run experiment: 'MSORT_THREADS=48 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.436972 seconds
2. 3.362898 seconds
3. 3.464680 seconds
4. 3.415517 seconds

#### 96 Threads 

Command used to run experiment: 'MSORT_THREADS=96 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.324123 seconds
2. 3.296442 seconds
3. 3.346476 seconds
4. 3.315759 seconds


## Host 2: My Macbook Pro

- CPU: Apple M3 Pro
- Cores: 11
- Cache size (if known):
- RAM: 18 GB
- Storage (if known): 460 GiB SSD
- OS: macOS 14.1 (Sonoma, build 23B2073)

### Input data

My data set is 100,000,000 integers large, which I created using "./numbers 1 100000000 > /tmp/big.txt" in the terminal.
It took msort 16.58 seconds to sort it, and about 582 processes were running before the experiments (`ps aux | wc -l`).


### Experiments

*Replace X, Y, Z with the number of threads used in each experiment set.*

#### 1 Threads

Command used to run experiment: 'MSORT_THREADS=1 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 15.964325 seconds
2. 15.938180 seconds
3. 16.145981 seconds
4. 16.295012 seconds

#### 2 Threads

Command used to run experiment: 'MSORT_THREADS=2 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 8.902632 seconds
2. 8.996836 seconds
3. 9.220606 seconds
4. 9.010208 seconds

#### 4 Threads

Command used to run experiment: 'MSORT_THREADS=4 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 5.178886 seconds
2. 5.218006 seconds
3. 5.202447 seconds
4. 5.174043 seconds

#### 8 Threads

Command used to run experiment: 'MSORT_THREADS=8 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.520530 seconds
2. 3.481047 seconds
3. 3.462852 seconds
4. 3.493921 seconds

#### 11 Threads

Command used to run experiment: 'MSORT_THREADS=11 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.454338 seconds
2. 3.446559 seconds
3. 3.510597 seconds
4. 3.549737 seconds

#### 22 Threads

Command used to run experiment: 'MSORT_THREADS=22 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.097594 seconds
2. 3.158027 seconds
3. 3.100926 seconds
4. 3.161713 seconds

#### 44 Threads

Command used to run experiment: 'MSORT_THREADS=44 ./tmsort /tmp/big.txt > /dev/null'

Sorting portion timings:

1. 3.162652 seconds
2. 3.068000 seconds
3. 3.101272 seconds
4. 3.106976 seconds


## Observations and Conclusions

The results of my experiment were different across my two hosts. For Host 1, where I used the Khoury server, the optimal
number of threads for my concurrent merge sort implementation was about 24 threads. However, with Host 2, my Macbook,
the optimal number of threads was 22. For Host 1, 24 is the number of cores, while for Host 2, 22 threads is the value double
the number of cores for my macOS machine, and performance stopped improving significantly with increases after those thread counts.

The performance plateaus at certain thread counts because the threads are taking turns on the same cores for the merge
sort to happen concurrently. Also, the final merge of all 100 million numbers only runs on one thread, so that part does
not get faster with more threads. On the Khoury server, about 1068 other processes were also running, so my threads were
competing with other users for the CPUs.
