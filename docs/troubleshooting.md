# Troubleshooting

## The miner does not start

| Message or symptom | What to do |
|---|---|
| `the following required arguments were not provided` | Give `-o` and `-w` (or `-u`) |
| `Lithops Miner is not set up yet` | Fill in `POOL` and `WALLET` at the top of the start script |
| The window closes at once | Start the miner from a terminal, or end your script with `pause`, to read the error |
| `unsupported pool scheme` | Use a plain TCP address; `ssl://` and `tls://` are not supported |
| `expected host:port` or `bad port` | Check the pool address |
| `unexpected argument` | Check the spelling against `lithops --help` |
| `... refusing to mine` | The self-test failed: the processor produced wrong results. Remove overclocking or undervolting and try again |
| Linux: `GLIBC_... not found` | The system is older than glibc 2.30; use a newer distribution |
| Linux: `Permission denied` | Run `chmod +x lithops start.sh` |
| Windows or your antivirus blocks the program | Mining software is often flagged. Check that the file's SHA256 matches the one published with the download before allowing it |
| Windows: a second file (`lithops-v0.1.0.exe`) appears next to `lithops.exe` while mining | Normal. It is removed automatically when the miner stops |

## Low hashrate

| Symptom | What to do |
|---|---|
| Much slower than similar processors, with the message `using the slow portable kernel` | The processor lacks AVX2; it cannot mine at full speed |
| Hashrate drops after a few minutes | Check processor temperature and cooling |
| Hashrate varies | Close other programs, or lower `--cpu-threads` to leave them room |

## Pool problems

| Message or symptom | What to do |
|---|---|
| `the pool refused the login` | Check the wallet address and password. Hoosat addresses need the `hoosat:` prefix. The miner keeps trying until you stop it |
| `no job from the pool for 60 s` | The connection or the pool stopped working. The miner reconnects; if it keeps happening, try another pool |
| `9 blocks in a row were not accepted` | Check that the pool is in sync and reachable with little delay, or give a second pool with another `-o` |
| `connect timed out` or `cannot connect` | Check the address, port, firewall and internet connection |
| `the pool closed the connection`, repeatedly | Check the wallet address and that the port is the pool's TCP port for Hoosat |
| Many stale shares | Choose a pool server closer to you |

## Screen problems

| Message or symptom | What to do |
|---|---|
| The panel is cut off | Widen the window to at least 105 characters |

## Security

Never share your wallet's private key or recovery phrase. The miner needs only your public wallet address.
