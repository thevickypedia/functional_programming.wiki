# Welcome to the functional_programming wiki!<br>
<br>
### ThreadPoolExecutor: <br>
Spins up multiple threads and using these threads to perform tasks in a concurrent fashion. By using multiple threads we can speed up applications which face an input/output based bottleneck during web crawling.<br>
<br>
### Multiprocessing: <br>
Runs a function code as different process. So if a multiprocess is set to run for 5 times, there will be 5 PIDs running where in general a code runs with a single PID.<br>
<br>
### Multithreading: <br>
Runs a function code as a single process but creates multiple threads within that process id. So if a multithread is set to run for 5 times, there will still be one PID running but creates multiple threads within.<br><br>
From stackoverflow: If max_workers is None or not given, it will default to the number of processors on the machine, multiplied by 5, assuming that ThreadPoolExecutor is often used to overlap I/O instead of CPU work and the number of workers should be higher than the number of workers for ProcessPoolExecutor.
<br>
<br>
<br>from concurrent.futures import ThreadPoolExecutor<br>
from multiprocessing import Process<br>
from threading import Thread<br>
import os<br>
import time<br>
<br>
<br>
<br>
----> starts pool execution clock **************************************************************************************<br>
start_pool = time.time()<br>
<br>
<br>
----> the loop runs for 50 million times<br>
def thread_pool():<br>
    for _ in range(50000000):  ----> _ is a throw away variable here as I'm going to use it anywhere in the loop<br>
        beta = 0<br>
<br>
<br>
----> executor below initiates the thread pool workers of how many times the function should be executed in sequence<br>
executor = ThreadPoolExecutor(max_workers=os.cpu_count())  ----> (number of CPUs in this case)<br>
executor.submit(thread_pool())  ----> triggers the function here<br>
<br>
print(f'ThreadPool execution time: {round(float(time.time() - start_pool), 2)} seconds')<br>
<br>
----> starts process execution clock **************************************************************************************<br>
start_process = time.time()<br>
<br>
<br>
def process_function():<br>
    for _ in range(50000000):  ----> runs loops for 50 million times<br>
        alpha = 0<br>
<br>
<br>
processes = []  ----> creates an empty list for processes<br>
<br>
----> the loop below appends the processes of how many times the function should be executed (number of CPUs in this case).<br>
for _ in range(os.cpu_count()):  ----> _ is a throw away variable here as I'm going to use it anywhere in the loop<br>
    processes.append(Process(target=process_function))  ----> **<br>
----> ** Note that we just pass the function unexecuted as we do not want to execute the function without multiprocessing<br>
<br>
----> starts the function as many times as in the processes<br>
for process in processes:<br>
    process.start()  ----> starts each process in the processes list<br>
<br>
----> finishes all the processes<br>
----> without using join() here, the code will continue to execute without finishing all the processes<br>
for process in processes:<br>
    process.join()<br>
<br>
----> prints the run time using multiprocessing<br>
print(f'Process execution time: {round(float(time.time() - start_process), 2)} seconds')<br>
<br>
----> starts thread execution clock **************************************************************************************<br>
start_thread = time.time()<br>
<br>
<br>
def thread_function():<br>
    for _ in range(50000000):  ----> runs loops for 50 million times<br>
        beta = 0<br>
<br>
<br>
threads = []  ----> creates an empty list for threads<br>
<br>
----> the loop below appends the threads of how many times the function should be executed (number of CPUs in this case).<br>
for _ in range(os.cpu_count()):  ----> _ is a throw away variable here as I'm going to use it anywhere in the loop<br>
    threads.append(Thread(target=thread_function))  ----> **<br>
----> ** Note that we just pass the function unexecuted as we do not want to execute the function without multithreading<br>
<br>
----> starts the function as many times as in the threads<br>
for thread in threads:<br>
    thread.start()  ----> starts each process in the processes list<br>
<br>
----> finishes threads, without using join() here, the code will continue to execute without finishing all the threads<br>
for thread in threads:<br>
    thread.join()<br>
<br>
----> prints the run time using multithreading<br>
print(f'Thread execution time: {round(float(time.time() - start_thread), 2)} seconds')<br>
<br>
----> starts normal execution clock **************************************************************************************<br>
start_general = time.time()<br>
<br>
<br>
def normal_function():<br>
    for _ in range(50000000):<br>
        beta = 0<br>
<br>
<br>
normal_function()<br>
print(f'Normal execution time: {round(float(time.time() - start_general), 2)} seconds')<br>
