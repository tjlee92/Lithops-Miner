# Command-line reference

```
lithops -o POOL -w WALLET [options]
```

On Windows the program is `lithops.exe`.

## General options

| Option | Default | Meaning |
|---|---|---|
| `-o`, `--pool` | required | Pool address. Repeat it, or separate addresses with commas, to add failover pools |
| `-w`, `--wallet` (also `-u`, `--user`) | required | Wallet address the pool pays, optionally followed by `.worker` |
| `--worker` | `lithops` | Worker (rig) name shown by the pool |
| `--password` | `x` | Pool password, if your pool uses one |
| `-a`, `--algo` | `hoohash` | Optional. `hoohash` is the only algorithm |
| `-h`, `--help` | | Show help |
| `-V`, `--version` | | Show the version |

## CPU options

| Option | Default | Meaning |
|---|---|---|
| `-t`, `--cpu-threads N` | see below | Number of mining threads |
| `--cpus LIST` | any | Pin threads to these logical CPUs, for example `0,2,4` or `0-7` |
| `--no-affinity` | off | Do not pin threads to CPUs |
| `--cpu-priority N` | `1` | `0` idle, `1` below normal, `2` normal |

## Benchmark report

| Option | Default | Meaning |
|---|---|---|
| `--no-report`, `--no-benchmark` | off | Do not send the one-time benchmark reports, to either site (see the README) |

The default thread count is one per entry in `--cpus` if you give it, otherwise all logical CPUs but one.

## Environment variables

| Variable | Effect |
|---|---|
| `LITHOPS_PLAIN` | Set to any value to turn off the full-screen panel on Windows and print plain lines |
| `LITHOPS_NO_REPORT` | Set to anything other than empty or `0` to turn off the one-time benchmark report (same as `--no-report`) |
| `RUST_LOG` | Overrides the log level |

All other settings are given on the command line.

## Worker names

The miner logs in to the pool as `wallet.worker`.

* `-w hoosat:YOUR_WALLET --worker rig1` logs in as `hoosat:YOUR_WALLET.rig1`.
* `-w hoosat:YOUR_WALLET.rig1` does the same. If the wallet value already contains a dot, `--worker` is ignored.
* With neither, the worker name is `lithops`.

## Pool addresses

The miner speaks Stratum (`htn-stratum-bridge`) over plain TCP. Accepted forms:

* `host:port`
* `stratum+tcp://host:port`, `stratum://host:port` or `tcp://host:port`

Encrypted connections (`stratum+ssl://`, `tls://`) are not supported.

## Failover

Give several pools in order of preference:

```
lithops -o POOL1:PORT -o POOL2:PORT -w hoosat:YOUR_WALLET
```

The miner reconnects automatically, moving to the next pool in the list after every disconnect. The waiting time starts at 5 seconds, doubles after each failed attempt up to 60 seconds, and resets after a connection has lasted more than a minute. A connection that brings no new job for 60 seconds is dropped. After the last pool, the miner starts again from the first.

A **refused login** is handled the same way: the miner shows the pool's reason and keeps trying.

If **9 blocks in a row are not accepted** (stale or rejected), the miner moves to the next pool in the list. With only one pool it stays there and keeps mining.

## Developer fee

The developer fee (1.5 %) is part of the program and has no option. See the [overview](../README.md#developer-fee).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Stopped normally (Ctrl+C) |
| `1` | Mining error, for example the self-test failed |
| `2` | Invalid or missing command-line options |
