# Official Implementation of the Paper "Adaptive Execution Engines via Microsecond-Scale Learning"

**Overview**
SYSX learns to select the optimal kernel for each data "morsel" using a microsecond-scale contextual multi-armed bandit algorithm. 
**Quick Start**
1. Download a dataset and extract it locally.
2. Edit `config.yml`, set `job_path` to the dataset root, and choose `policy` and hyperparameters.
3. Build and run:

```bash
cargo build --release
./target/release/query_executor --config-path config.yml --queries-path queries/imdb.jsonl
```

Or run via cargo:

```bash
cargo run --release --bin query_executor -- --config-path config.yml --queries-path queries/imdb.jsonl
```

**Datasets**
- [IMDb](https://drive.usercontent.google.com/download?id=11iyeP2fBfLnWFGxXGOa8TANte21dPD9E&export=download&authuser=0)
- [DSB](https://drive.usercontent.google.com/download?id=1H3AR4qrK5LNj9KbyCbnsdhcBX2Q0lqjc&export=download&authuser=0)
- [STACK](https://www.dropbox.com/scl/fi/1g0c12ddzluxm4cd7d6hm/so_pg13?rlkey=y2lvoy9c9h1xcy8t0zi61yo0r&e=1&dl=0)

`job_path` points to the dataset root.

**Build and Run**
- Build: `cargo build --release`
- Execute: `./target/release/query_executor --config-path config.yml --queries-path queries/imdb.jsonl`
- Run a single query (0-based): `--query 0`
- Repeat and epoch control flags: `--n-times 3 --n-epochs 2`

**Outputs**
- The console prints execution times for each query.
- At the end, it prints a total time and a JSON payload like `{"times":[[{"order_id":0,"time":123}]]}` where `time` is in nanoseconds.
- Reported times include dataset loading, chunking, and merging, which are not part of pure query processing. Remove those phases or exclude their time costs if you need more accurate query-processing time.
