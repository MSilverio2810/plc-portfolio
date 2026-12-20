# PLC Batch Counter Machine: Ladder Logic with Latched Start/Stop

A ladder logic (IEC 61131-3) program for a simulated automated product line. Raw products "arrive" on a timer, are counted into batches of 10, each full batch is processed and counted, and after 15 batches the machine holds for 5 seconds, clears its counters and stops itself. A Stop button halts and resets the machine at any time.

Built and tested in the [rungs.dev](https://studio.rungs.dev) ladder simulator using Logix-style instructions: `TON` timers, `CTU` counters, `RES`, `OTL` and `OTU`.

**Author:** Mario Silverio, Mechanical Engineer (HVAC and industrial automation background), building a controls and PLC programming portfolio.

Simulation link: https://studio.rungs.dev/draft

## What it demonstrates
| Concept | Where |
|---|---|
| **Latching circuit** (`OTL` / `OTU`) with Start, Stop and automatic end-of-run stop | Rungs 0, 8, 9 |
| **Self-resetting TON timer** as a simulated sensor, so counters can be tested with no hardware | Rungs 1, 3 |
| **Chained CTU counters**: products (10) feed batches (15) | Rungs 2, 6 |
| **Sequencing** with `.DN` and `.EN` bits: processing delay, final hold, auto-reset | Rungs 4, 5, 7 |
| **Interlocked intake**: product counting pauses while a batch is processed and during the final hold | Rung 1 |
| **Stop and reset** of timers and counters | Rungs 8, 9 |

## Sequence of operation
![Sequence of operation flowchart](docs/sequence-of-operation.png)

## Logic
| Rung | Logic | Purpose |
|---|---|---|
| 0 | (StartPB or StartMachine), not StopPB -> OTL StartMachine | Start the machine (latched) |
| 1 | StartMachine, not StopBatch.EN, not Raw_Product_Batch.DN -> TON Raw_Product_Output (250) | Product pulse generator, paused while a batch is processed and during the final hold |
| 2 | Raw_Product_Output.DN, not Refined_Product_Batch.DN -> CTU Raw_Product_Batch (10) | Count raw products |
| 3 | Raw_Product_Output.DN -> RES Raw_Product_Output | Restart the pulse timer |
| 4 | Raw_Product_Batch.DN -> TON Machine_To_Machine_Time (500) | Processing delay |
| 5 | Machine_To_Machine_Time.DN -> OTE Processed_BatchComplete, RES Raw_Product_Batch | One-scan "batch processed" pulse, clear the product count |
| 6 | Processed_BatchComplete -> CTU Refined_Product_Batch (15) | Count processed batches |
| 7 | Refined_Product_Batch.DN -> TON StopBatch (5000) | Hold after the last batch |
| 8 | StopBatch.DN -> OTU StartMachine, RES both counters | End of run: stop and reset |
| 9 | StopPB -> OTU StartMachine, RES both counters | Manual stop and reset |

Timer presets are in milliseconds.

## Tags
| Tag | Type | Role |
|---|---|---|
| StartPB | Input | Start push button |
| StopPB | Input | Stop push button (true = pressed) |
| StartMachine | Output (latched) | Machine running |
| Raw_Product_Output | TIMER 250 | Simulated raw product sensor pulse |
| Raw_Product_Batch | COUNTER 10 | Products per batch |
| Machine_To_Machine_Time | TIMER 500 | Processing delay |
| Processed_BatchComplete | Output | One-scan "batch processed" pulse |
| Refined_Product_Batch | COUNTER 15 | Batches per run |
| StopBatch | TIMER 5000 | Hold after the last batch |

## Timing (from a scan-by-scan model, 10 ms scan assumed)
| Event | Time after Start |
|---|---|
| First product counted | about 0.24 s |
| 10th product (Raw_Product_Batch.DN) | about 2.49 s |
| First batch processed | about 2.98 s |
| Each further batch | about 3.0 s |
| 15th batch (Refined_Product_Batch.DN) | about 44.8 s |
| Hold ends, machine stops and resets | about 49.8 s |

Confirm these on the simulator, since the real scan time may shift them by a few milliseconds.

## Test cases
| # | Action | Expected | Result |
|---|---|---|---|
| 1 | Press and release StartPB | StartMachine turns on and stays on | ☐ |
| 2 | Run | Raw_Product_Batch.ACC rises by 1 every 250 ms | ☐ |
| 3 | 10th product | Raw_Product_Batch.DN, intake pauses, after 500 ms Processed_BatchComplete pulses for one scan, product count resets to 0, Refined_Product_Batch.ACC +1 | ☐ |
| 4 | Press StopPB during a run | StartMachine off, both counters 0, nothing counts | ☐ |
| 5 | Press StartPB after a stop | Fresh run from 0 | ☐ |
| 6 | 15th batch | Refined_Product_Batch.DN, intake pauses, 5 s hold | ☐ |
| 7 | Hold ends | StartMachine unlatches, both counters reset to 0, machine stops | ☐ |
| 8 | Press StartPB after a finished run | New run starts | ☐ |

## Design decisions and bugs fixed
- **A count-down bit (`.CD`) was used as a lock condition.** `.CD` never turns on for a `CTU`. Replaced by sequencing with `StopBatch.EN` and `Refined_Product_Batch.DN`.
- **Counters did not reset**, so the machine locked after one run. They now reset themselves at the end of the run and on Stop.
- **A "batch complete" latch was unlatched with `OTU` but never set with `OTL`**, so the machine never stopped. The run state is now a single latched `StartMachine`.
- **The Stop button did not stop the machine.** An `OTL` only sets the bit, so pressing Stop left the latch on. Rung 9 now unlatches it.
- **Reset pulse order matters.** The `RES Raw_Product_Output` rung comes after the counter rung, so `Raw_Product_Output.DN` is seen for exactly one scan and counts once.

## Known limitations and next steps
- [ ] Stop is wired as "true = pressed". A real NC stop button reads true at rest, so use `XIC(StopPB_OK)` for fail-safe behavior
- [ ] Add an E-stop input that stops the machine
- [ ] Products are simulated by a timer. Replace with a real sensor input (photo-eye) for hardware use

## Repo layout
```
Automated_Counter_Machine.rungs
README.md
  Automated Counter Machine.gif
  sequence-of-operation.png
  ladder.png
```
