# Titan configuration

```
export RADICAL_SAGA_PTY_VERBOSE="DEBUG"
export RADICAL_VERBOSE="DEBUG"
export RADICAL_LOG_TGT="/ccs/home/<user>/radical_rct.log"
export RADICAL_PILOT_PROFILE="True"
export RADICAL_PROFILE="True"
export RADICAL_SAGA_PTY_VERBOSE="DEBUG"
export LD_PRELOAD="/lib64/librt.so.1"
module load curl
module swap PrgEnv-pgi PrgEnv-gnu
module load python
```

## RADICAL-Pilot configuration

 * ornl.titan_orte
 * umgr DB pull delay: 30sec; bulk collection time: 5sec; bulk size: 1024
 * agent DB pull delay: 10sec; bulk collection time: 10sec; bulk size: 1024
 * DB: `export RADICAL_PILOT_DBURL='mongodb://lgn:pswd@mongodb-radical-benchmark.apps.ccs.ornl.gov:30008/htcbenchmark'`
