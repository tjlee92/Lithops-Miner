# Mining Hoosat (Hoohash)

```
lithops -o stratum+tcp://POOL_HOST:PORT -u hoosat:YOUR_WALLET.rig1
```

Include the `hoosat:` prefix in the wallet address. `-u` and `-w` are the same option.

## Pools

The miner speaks the `htn-stratum-bridge` protocol over plain TCP. TLS is not supported.

## Processor

Lithops mines on the CPU. It picks the fastest code path your processor supports:

| Code path | Processors |
|---|---|
| AVX-512 | AMD Zen 4 and newer, Intel Ice Lake servers and newer server chips, among others |
| AVX2 | Most 64-bit processors from about 2015 on |
| Portable | Anything else; much slower |

The start-up message names the path in use. AVX-512 has been measured on Linux with an AMD Zen 5 processor; it has not been tested on Windows or on Intel processors.

## Threads

By default the miner uses all logical CPUs but one, and places one thread on every core before any core gets a second one.

| Goal | Option |
|---|---|
| Use 8 threads | `--cpu-threads 8` |
| Use logical CPUs 0 to 7 | `--cpus 0-7` |
| Let the system place the threads | `--no-affinity` |
| Give other programs more room | `--cpu-priority 0` |

If you also mine with your graphics cards on the same computer, leave them some processor threads: lower `--cpu-threads` and watch their hashrate.

## Accuracy

The miner uses a fast method that gets a small fraction of hashes wrong. Wrong results are never submitted, because every share is checked exactly first.

## Self-test

At start-up the miner checks its results against known Hoosat blocks. If the check fails, the miner does not start, because it could not produce or verify shares.

## Example

6 threads:

```
lithops -o stratum+tcp://POOL_HOST:PORT -u hoosat:YOUR_WALLET.rig1 --cpu-threads 6
```
