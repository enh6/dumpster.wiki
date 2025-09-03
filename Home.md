access github repo by token
```
git remote set-url origin https://enh6:<TOKEN>@github.com/enh6/<REPO>.git
```

run & stop multiple programs:
```
trap "kill 0" EXIT

for ((i = 0; i<40; i++));
do
    numactl -C $i ./matmul &
done

wait
```

run C/C++ file as bash script:
```
#if 0
g++ $0
exit
#endif
```

run python file as bash script:
```
''''echo $0
exit
'''
```

run javascript file as bash script:
```
/* &> /dev/null
echo $0
exit
*/
```

Vim line ending: `:set ff=unix` `:set ff=dos`

Vim replace word: `:%s/foo/bar/g`

Vim tab to space: `:set et|retab`

Vim indent: `:set ts=4 sw=4`

Vim paste: `:set paste` `:set nopaste`

patch a git diff: `patch -p1 < git.diff`

No tmp space for pip install:  `TMPDIR=tmpdir pip install --cache-dir=tmpdir --build tmpdir tensorflow`

bazel temp folder: `$TEST_TMPDIR`

MKL setting:
```
export OMP_NUM_THREADS=8
export KMP_BLOCKTIME=1
export KMP_AFFINITY=granularity=fine,compact,1,0
```

Douban pypi: `pip config set global.index-url https://pypi.douban.com/simple`

Load dynamic library:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/...
LD_PRELOAD=/lib64/libtcmalloc.so
```

CPU usage: `mpstat -P ALL 5 5`

Numa control: `numactl --cpunodebind=0 --membind=0`

taskset: `taskset -c 0-7`

Perf:
```
perf record --call-graph dwarf
perf report
```

Memory allocation profile using tcmalloc:
```
LD_PRELOAD=./libtcmalloc.so HEAPPROFILE=profile program
./pprof --svg program profile.0001.heap profile.0002.heap ... > profile.svg
```

redirect stdout and stderr: `&>` redirect stderr to stdout: `2>&1`

motinor CPU frequency:
```
watch -n.1 "grep 'cpu MHz' /proc/cpuinfo | nl -v 0"
```
or `turbostat`

set performance governor:
```
for i in `ls /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`; do echo "performance" > $i; done
```
or
```
cpupower frequency-set -g powersave
```

set CPU frequency:
```
cpupower -c 0-23 frequency-set --min 2.0GHz --max 2.0GHz
```

copy file through jump server:
```
scp -J user@A,user@B user@C:/path
```

Terminal move cursor to begin: `CTRL+A` and end: `CTRL+E`

Terminal delete from cursor to begin: `CTRL+U`, to end: `CTRL+K`
