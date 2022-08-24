## An easy deploy script to deploy your oceanbase
First build your oceanbase source code.

Then run the script and configure {Your_Binary_Path}

```
ip="127.0.0.1"
name="my-observer"
rpc_port=43302
mysql_port=43303

observer_binary={Your_Binary_Path}
DIR=$(pwd)

# kill -9 `pgrep observer`
# sleep 3

rm -rf log/ etc/ run/
rm -rf store/

mkdir store
mkdir store/ilog
mkdir store/clog
mkdir store/slog
mkdir store/sstable

ulimit -n 655350
ulimit -c unlimited
ulimit -s 8192
ulimit -u unlimited

$observer_binary -P $rpc_port -p $mysql_port -n $name -d `pwd`/store -z zone1 -c 1 -l INFO -i lo -r $ip:$rpc_port:$mysql_port -o memory_limit=200G,cache_wash_threshold=1G,net_thread_count=24,cpu_quota_concurrency=2,minor_freeze_times=10,cpu_count=64,major_freeze_duty_time=Disable,schema_history_expire_time=1d,workers_per_cpu_quota=10,enable_separate_sys_clog=FALSE,_flush_clog_aggregation_buffer_timeout=1ms,_clog_aggregation_buffer_amount=4,datafile_disk_percentage=50,__min_full_resource_pool_memory=268435456,system_memory=20G,trace_log_slow_query_watermark=10s,datafile_size=10G,enable_merge_by_turn=FALSE,stack_size=512K,enable_record_trace_log=False,system_trace_level=0,enable_sql_audit=False,enable_perf_event=False,_ob_enable_prepared_statement=True

sleep 10

mysql -h$ip -P$mysql_port  -uroot -e "alter system bootstrap REGION 'sys_region' ZONE 'zone1' SERVER '$ip:$rpc_port'"

sleep 3

mysql -h$ip -P$mysql_port  -uroot -e "create resource unit unit1 max_cpu=8, max_memory='10G', max_iops=100000, max_session_num=256, MIN_CPU=8, MIN_MEMORY='10G', MIN_IOPS=10000, max_disk_size='100G';"

mysql -h$ip -P$mysql_port  -uroot -e "create resource pool pool1 unit = 'unit1', unit_num = 1;"

mysql -h$ip -P$mysql_port  -uroot -e "create tenant mysql primary_zone='zone1', resource_pool_list=('pool1') set ob_compatibility_mode='mysql';"
```