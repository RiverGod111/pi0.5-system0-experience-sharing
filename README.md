# π0.5 × System 0: Piper Real-World Deployment Notes

**English** | [简体中文](README.zh-CN.md)

From action chunks to continuous execution: engineering notes on RTC, scheduling, trajectory transitions, CAN feedback, and fault handling.

> This is a documentation repository, not a runnable controller or model release. **System 0** here means real-time action generation and execution adaptation, not a standardized architectural definition. Piper firmware handles the motor servo loops.

## Contents

- [Execution architecture](#execution-architecture)
- [Three different frequencies](#three-different-frequencies)
- [Actions and time alignment](#actions-and-time-alignment)
- [A practical jitter workflow](#a-practical-jitter-workflow)
- [Latency and feedback diagnostics](#latency-and-feedback-diagnostics)
- [Fault handling](#fault-handling)
- [Validation and adaptation](#validation-and-adaptation)
- [References](#references)

## Execution architecture

```mermaid
flowchart TD
    O["Camera and joint observations"] --> P["π0.5 inference + RTC"]
    P --> A["Action representation recovery"]
    A --> T["Time alignment: skip expired actions"]
    subgraph OPT["Execution-side trajectory optimization"]
        T --> Q["Joint interpolation and per-joint reversal handling"]
        Q --> H["Hold until return / normal short transition"]
        H --> G["Gripper opening deadband"]
        G --> V["Limit and curve overshoot checks"]
    end
    V --> B["Final execution plan"]
    B --> S["Clock-driven command delivery"]
    S --> C["SDK / CAN"]
    C --> R["Piper firmware and motors"]
    R --> F["Feedback reception and checks"]
    F --> O
    B -. "Final plan prefix" .-> P
```

Unnormalization may already happen inside the policy server. These are logical stages, not a requirement to implement every stage on the client. Decouple observation, inference, sending, and logging so expensive work does not block command delivery.

Execution-side optimization goes beyond interpolation. **Per-joint reversal handling** detects backtracking at same-direction chunk transitions and holds until a return point when one exists; joints that do not meet the conditions use the normal short transition. A **gripper deadband** suppresses small opening changes. The final plan drives both command delivery and subsequent RTC prefixes. SG filtering was removed and is not part of the current pipeline.

## Three different frequencies

These are examples from recorded project configurations, not universal recommendations for Piper.

| Frequency | Project example | Meaning |
|---|---|---|
| Model action rate | 30 Hz, 50 steps per chunk | Physical time grid represented by model outputs |
| Inference request rate | Asynchronous, nominally about 1.5 Hz | Request after roughly 20 model steps; actual timing depends on readiness and scheduling |
| Target send rate | Configured at 60 Hz | Interpolated targets sent to the controller; measured throughput may be lower |
| Internal motor servo rate | Not verified | Firmware control loop, distinct from CAN command delivery |

**Sending a target does not mean the robot has reached it.** Faster inference improves feedback responsiveness but does not eliminate controller lag.

## Actions and time alignment

### Action contract

The adapted output in this project is six absolute joint angles in radians and one gripper opening in meters. Recheck the following whenever changing checkpoints:

- Action space, dimensions, joint order, units, and gripper direction and calibration.
- Whether normalization statistics match training and whether the server already unnormalizes actions.
- Incremental deltas must accumulate; offsets relative to the current observation must each use the same observation state.
- EEF actions additionally require frame, rotation, and kinematic conversions; they cannot be passed directly to a joint interface.

### Asynchronous chunk replacement

1. Continue executing A while acquiring observations and inferring B.
2. When B arrives, measure elapsed trajectory time relative to its observation.
3. Skip expired actions, process the transition, and install the remaining plan.
4. Use the final processed plan as the next RTC prefix so guidance matches execution.

Keep model steps, interpolated send steps, and physical time distinct. RTC's delay estimate constrains generation; the actual entry index still needs updating at arrival. Stop on expired results or exhausted buffers rather than waiting indefinitely.

### Stable command delivery

- Schedule an independent sender against a monotonic clock at absolute deadlines: `t0 + n / f_send`.
- Avoid sleeping a fixed duration after each iteration: processing time then accumulates into the period.
- On lateness, select targets for the current time instead of bursting stale commands; stop on excessive lateness.
- A normal Windows thread is not hard real-time. Measure actual intervals rather than trusting the configured rate.

## A practical jitter workflow

Inspect raw predictions, processed plans, sent targets, and feedback together before choosing where to intervene.

| Symptom | Check first | Intervention |
|---|---|---|
| Jump at a chunk boundary | Entry index, prefix transforms, target mismatch | RTC, time alignment, short transition |
| Reversals within a chunk | Whether raw predictions already oscillate | Evaluate local filtering without removing necessary turns |
| Smooth targets but physical oscillation | Tracking lag, load, controller response | Align commands and feedback; inspect execution |
| Pause followed by a sudden catch-up | Late scheduling, communication backlog, inference budget | Stable cadence and blocking diagnostics |
| Small repeated gripper changes | Opening noise versus fine manipulation needs | Small deadband while preserving clear opening and closing |

### RTC and interpolation solve different problems

**RTC** encourages consistency between chunks during generation; it is not a whole-trajectory filter. Stronger guidance can increase deviations, so tuning its coefficient alone is insufficient. With observation, prefix, and noise fixed, inspect prefix error after each denoising step and behavior near the entry point.

**Linear interpolation** splits larger position steps into smaller target updates, reducing discontinuities introduced by sparse delivery. It does not remove reversals or guarantee continuous velocity or acceleration. Check CAN load and feedback latency before increasing the send rate.

### Per-joint reversal handling

This is a heuristic for boundary backtracking, not a general trajectory planner:

1. Compare recent A motion with B motion near entry, ignoring near-zero changes.
2. If trends agree but B starts behind A's last sent target, mark a suspected reversal.
3. If B later reaches that target, hold that joint until the return point. Other joints follow the original timeline; do not independently skip their time steps.
4. Without a return point, use the normal transition. Recompute the decision when a new chunk arrives.

The reference is the **last sent target**, not measured position. Holding can introduce pauses and restarts and can change the end-effector path. A shared timeline does not guarantee simultaneous physical arrival. Short transitions also require overshoot checks.

### Filtering tradeoffs

- SG filtering was evaluated and later removed: smaller local variations do not guarantee better boundary consistency or task performance.
- Apply a gripper deadband relative to the last accepted opening: hold below the threshold and update when accumulated change reaches it.
- Filter before the final boundary transition, check limits afterward, and update the plan used by RTC.
- A smoother curve is not automatically a more successful policy.

## Latency and feedback diagnostics

| Measurement | Purpose |
|---|---|
| Image age and inter-camera skew | Detect stale or misaligned observations |
| Observation preparation, transport, inference, entry latency, and P95 | Locate bottlenecks and latency tails |
| Send intervals, lateness, and send-call duration | Separate scheduling delays from driver waits |
| Feedback age and inter-joint-group skew | Detect stale data and inconsistent assembled poses |
| Boundary mismatch, tracking error, and target direction changes | Separate generation from execution issues |
| Success rate, completion time, and fault count | Evaluate practical benefit |

Useful interventions:

- Keep cameras running between trials and separate browser preview from policy image acquisition.
- Record both adapter and host receive timestamps on CAN timeouts. Establish their clock relationship before analyzing transport delays and read backlog.
- CAN transmission and reception share bus capacity. USB, drivers, CPU scheduling, and locks can also cause delays; separate threads do not eliminate contention.
- Higher sending rates, looser timeouts, and faster inference are not universal fixes.
- `Δq_cmd / Δt` is reference command velocity, not measured joint velocity. Estimate actual motion from time-aligned feedback.

## Fault handling

| Stage | Checks or action |
|---|---|
| Startup | Model and device identity, mode, enable state, faults, limits, initial pose |
| Execution | Non-finite actions, position violations, stale observations or feedback, joint-group skew, abnormal tracking error |
| Scheduling | Response sequence, result expiry, remaining action budget, excessive sender lateness |
| Stop | Attempt position hold and confirm with fresh feedback; otherwise attempt electronic stop |
| Recovery | Recheck state; do not automatically resume the old trajectory |

Clamp only small, evaluated limit violations; reject large ones. Thresholds depend on hardware, load, and task.

**Do not use motor disable as the default stop.** Electronic stop must not be assumed to mean damping. Software cannot guarantee support during power or communication loss. This project does not provide complete, validated workspace or self-collision protection.

## Validation and adaptation

1. Verify the action contract and controller interface before short, low-risk trials.
2. Save raw actions, final plans, sent commands, feedback, and timestamps.
3. Change one major variable at a time and retain configuration records and rollback versions.
4. Start with offline replay, then controlled closed-loop tests. Compare smoothness, path deviation, and task success together.

Offline replay cannot establish closed-loop benefit: different actions lead to different future observations and predictions. These notes do not provide cross-hardware guarantees or controlled benchmark results.

Issues with reproduction conditions, configuration, expected versus actual behavior, and sanitized logs are welcome. Do not upload passwords, tokens, or private network details.

## References

- [OpenPI](https://github.com/Physical-Intelligence/openpi): policy inference, action transforms, and deployment interfaces.
- [LeRobot](https://github.com/huggingface/lerobot): robot datasets, policies, and hardware integration.
- [SERL](https://github.com/rail-berkeley/serl): real-world system organization and experimental workflows.
- [Piper SDK](https://github.com/agilexrobotics/piper_sdk): check protocols and interfaces against the version in use.
- [SciPy Savitzky–Golay filter](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.savgol_filter.html): filtering semantics and boundary handling.

The documentation structure draws on these projects. They have not validated or endorsed this deployment approach.
