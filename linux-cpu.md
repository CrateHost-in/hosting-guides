# Trace a latency spike on a Linux VPS

Use a 60-second window during reproducible load. Record request rate, p99 duration and errors at the start and end. Keep CPU settings unchanged until you have a baseline.

## 1. Locate the process

On a Docker host with cgroup v2, substitute the actual service name.

```sh
docker inspect -f 'pid={{.State.Pid}} restarts={{.RestartCount}}' api
pid=$(docker inspect -f '{{.State.Pid}}' api)
cat "/proc/$pid/cgroup"
```

A running process should have a positive PID. A line beginning with 0:: gives the unified path. A restart during the sample invalidates the comparison.

## 2. Compare two layers

In one terminal run `mpstat -P ALL 1 60` from sysstat. In another, from [cgroup-pulse](https://github.com/CrateHost-in/cgroup-pulse), run

```sh
group=$(awk -F: '$1=="0" {print $3}' "/proc/$pid/cgroup")
test -n "$group" && python3 pulse.py "/sys/fs/cgroup$group" --seconds 60
```

| Observation | Next experiment |
| --- | --- |
| Throttled periods rise with p99 | Repeat with fewer CPU-bound workers at a fixed request rate. Check ancestor quotas too. |
| One vCPU stays busy and others idle | Profile that process for serial work or an affinity restriction. |
| High steal time across samples | Collect UTC timestamps, per-CPU output and a quiet baseline for the provider. |
| Little CPU pressure | Check upstream timeouts, connection pool wait and storage latency. |

Compare completed requests per second and errors as well as p99. Revert worker changes if throughput falls or queues grow. A throttle percentage describes periods, not lost processing time.

[Linux scheduler bandwidth accounting](https://docs.kernel.org/scheduler/sched-bwc.html) · [CrateHost VPS](https://cratehost.in/vps)
