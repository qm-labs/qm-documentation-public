---
search:
  boost: 1.5
---

# Quantum Machine API

!!! Note
    This page shows the QM API used with the OPX+ with QOP 2.x. It is also supported by the OPX1000 with QOP 3.x, but some functions have changed and will give a deprecation warning.
    For the OPX1000, see the [OPX1000 Quantum Machine API](qm_opx1000_api.md), which includes the arguments added in QOP 3.x, such as the `config` argument of `execute()`.

::: qm.quantum_machine.QuantumMachine

## Queue API

::: qm.jobs.job_queue_base.QmQueueBase

::: qm.jobs.job_queue_old_api.QmQueue