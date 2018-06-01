The Bitbucket plug-in _Prometheus Exporter For Bitbucket_ exposes Bitbucket JVM and application metrics for pull by [Prometheus](https://prometheus.io/).

### [Installation and upgrade:](#installation)

Open Bitbucket's plug-in manager, and in the Find new add-ons section search for _Prometheus Exporter For Bitbucket_ and click Install. Alternatively, you can start from the Atlassian Marketplace page of [Prometheus Exporter For Bitbucket](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.prom-bitbucket-exporter).

### [Usage:](#usage)

After plug-in is successfully installed the following link can be used to expose metrics: _<baseurl>/plugins/servlet/prometheus/metrics_

The _prometheus.yml_ settings looks like:
```
scrape_configs:
  - job_name: 'bitbucket'
    scheme: https #change to http if don't you have https
    metrics_path: '/<your_bitbucket_context_path>/plugins/servlet/prometheus/metrics'
    static_configs:
      - targets: ['myhost:1990']
```

Optionally you can configure secret token to allow access only by token. On _Confluence administration_ locate and click _Prometheus Exporter Settings_. In opened window specify secret token. The scrape URL will be then: _<baseurl>/plugins/servlet/prometheus/metrics?token=secrettoken_. See, example:
<center><img src="bit-conf.png"/></center>

then prometheus.yml settings should looks like:
```
  - job_name: 'confluence'
    scheme: https #change to http if don't you have https
    metrics_path: '/<your_bitbucket_context_path>/plugins/servlet/prometheus/metrics'
    params:
         token: ['1234567890'] # i'd reccomend use 128 symbol lenght long [A-Za-z0-9]
    static_configs:
      - targets: ['myhost:1990']
```

### [Metrics:](#metrics)

```
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 2370269.45
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.50159929948E9
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 610.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 4096.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 1.1072339968E10
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 4.665839616E9
# HELP jvm_classes_loaded The number of classes that are currently loaded in the JVM
# TYPE jvm_classes_loaded gauge
jvm_classes_loaded 52649.0
# HELP jvm_classes_loaded_total The total number of classes that have been loaded since the JVM has started execution
# TYPE jvm_classes_loaded_total counter
jvm_classes_loaded_total 59339.0
# HELP jvm_classes_unloaded_total The total number of classes that have been unloaded since the JVM has started execution
# TYPE jvm_classes_unloaded_total counter
jvm_classes_unloaded_total 6690.0
# HELP jvm_gc_collection_seconds Time spent in a given JVM garbage collector in seconds.
# TYPE jvm_gc_collection_seconds summary
jvm_gc_collection_seconds_count{gc="G1 Young Generation",} 164442.0
jvm_gc_collection_seconds_sum{gc="G1 Young Generation",} 3144.588
jvm_gc_collection_seconds_count{gc="G1 Old Generation",} 0.0
jvm_gc_collection_seconds_sum{gc="G1 Old Generation",} 0.0
# HELP jvm_info JVM version info
# TYPE jvm_info gauge
jvm_info{version="1.8.0_91-b14",vendor="Oracle Corporation",} 1.0
# HELP jvm_memory_bytes_used Used bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_used gauge
jvm_memory_bytes_used{area="heap",} 2.767455224E9
jvm_memory_bytes_used{area="nonheap",} 5.03336752E8
# HELP jvm_memory_bytes_committed Committed (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_committed gauge
jvm_memory_bytes_committed{area="heap",} 3.358588928E9
jvm_memory_bytes_committed{area="nonheap",} 5.49502976E8
# HELP jvm_memory_bytes_max Max (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_max gauge
jvm_memory_bytes_max{area="heap",} 4.294967296E9
jvm_memory_bytes_max{area="nonheap",} -1.0
# HELP jvm_memory_pool_bytes_used Used bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_used gauge
jvm_memory_pool_bytes_used{pool="Code Cache",} 1.85266048E8
jvm_memory_pool_bytes_used{pool="Metaspace",} 2.82664104E8
jvm_memory_pool_bytes_used{pool="Compressed Class Space",} 3.54066E7
jvm_memory_pool_bytes_used{pool="G1 Eden Space",} 1.229979648E9
jvm_memory_pool_bytes_used{pool="G1 Survivor Space",} 6.6060288E7
jvm_memory_pool_bytes_used{pool="G1 Old Gen",} 1.471415288E9
# HELP jvm_memory_pool_bytes_committed Committed bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_committed gauge
jvm_memory_pool_bytes_committed{pool="Code Cache",} 1.9922944E8
jvm_memory_pool_bytes_committed{pool="Metaspace",} 3.09460992E8
jvm_memory_pool_bytes_committed{pool="Compressed Class Space",} 4.0812544E7
jvm_memory_pool_bytes_committed{pool="G1 Eden Space",} 1.491075072E9
jvm_memory_pool_bytes_committed{pool="G1 Survivor Space",} 6.6060288E7
jvm_memory_pool_bytes_committed{pool="G1 Old Gen",} 1.801453568E9
# HELP jvm_memory_pool_bytes_max Max bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_max gauge
jvm_memory_pool_bytes_max{pool="Code Cache",} 2.5165824E8
jvm_memory_pool_bytes_max{pool="Metaspace",} -1.0
jvm_memory_pool_bytes_max{pool="Compressed Class Space",} 1.073741824E9
jvm_memory_pool_bytes_max{pool="G1 Eden Space",} -1.0
jvm_memory_pool_bytes_max{pool="G1 Survivor Space",} -1.0
jvm_memory_pool_bytes_max{pool="G1 Old Gen",} 4.294967296E9
# HELP bitbucket_success_auth_count User Success Auth Count
# TYPE bitbucket_success_auth_count counter
bitbucket_success_auth_count{username="user001",} 1.0
bitbucket_success_auth_count{username="user002",} 1.0
bitbucket_success_auth_count{username="user003",} 2.0
# HELP bitbucket_failed_auth_count User Failed Auth Count
# TYPE bitbucket_failed_auth_count counter
bitbucket_failed_auth_count{username="user005",} 1.0
bitbucket_failed_auth_count{username="user006",} 1.0
# HELP bitbucket_repo_push_count Repository Pushes Count
# TYPE bitbucket_repo_push_count counter
bitbucket_repo_push_count{repository="repo1",username="user001",} 1.0
bitbucket_repo_push_count{repository="repo2",username="user002",} 3.0
bitbucket_repo_push_count{repository="repo3",username="user001",} 1.0
# HELP jvm_threads_current Current thread count of a JVM
# TYPE jvm_threads_current gauge
jvm_threads_current 501.0
# HELP jvm_threads_daemon Daemon thread count of a JVM
# TYPE jvm_threads_daemon gauge
jvm_threads_daemon 462.0
# HELP jvm_threads_peak Peak thread count of a JVM
# TYPE jvm_threads_peak gauge
jvm_threads_peak 1044.0
# HELP jvm_threads_started_total Started thread count of a JVM
# TYPE jvm_threads_started_total counter
jvm_threads_started_total 1882150.0
# HELP jvm_threads_deadlocked Cycles of JVM-threads that are in deadlock waiting to acquire object monitors or ownable synchronizers
# TYPE jvm_threads_deadlocked gauge
jvm_threads_deadlocked 0.0
# HELP jvm_threads_deadlocked_monitor Cycles of JVM-threads that are in deadlock waiting to acquire object monitors
# TYPE jvm_threads_deadlocked_monitor gauge
jvm_threads_deadlocked_monitor 0.0
```
### [Examples:](#examples)

1. JVM Threads
<center><img src="git-threads.png"/></center>

2. Memory
<center><img src="git-memory.png"/></center>

3. Commits Count
<center><img src="git-commits.png"/></center>
