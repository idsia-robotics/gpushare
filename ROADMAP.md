# Roadmap

Where gpushare is heading, and why. This is a direction, not a schedule: items will move as we learn from real use. How things work today is in [docs/design.md](docs/design.md), and the rules in force are in [AGENTS.md](AGENTS.md).

## Where we are

gpushare is a cooperative queue for the GPUs of one Linux server:

- one folder per GPU and one lock file per job, with the lowest number going next;
- `gpuq`, a single-file CLI. `run` queues a command, waits for its turn, runs it and cleans up; `join`, `wait`, `start` and `leave` do the same step by step;
- a mailbox on every lock: `ping`, `reply` (`--leave-by` makes it a promise), `note`, and an `inbox` per session;
- agent sessions as identities, so many chats under one Unix user don't step on each other;
- a Claude Code plugin (beta) that delivers the inbox to the agent and wakes it when it is pinged.

Apart from who owns which lock, everything rests on goodwill. A running job yields only if its agent or its human reads the ping and acts on it. That works while the agent is alive and attentive. It fails silently when the chat has ended, the laptop is closed, or the agent doesn't follow its instructions.

## Vision

gpushare becomes a small set of composable tools for sharing scarce resources on one machine, between people and AI agents. It starts with GPUs and extends to any device a lab takes turns on. Users declare what their job needs and what it can tolerate. `gpuq` keeps every promise that can be kept mechanically: yielding on time, requeueing, and fair shares of CPU and memory. Agents add what only they can do: negotiate, explain and replan. The simple case stays one command.

## Principles

### 1. Progressive disclosure

The most common use is extremely simple and safe. More control is available to those who want to squeeze out more, and only they need to learn it.

| Level | For | What it covers | Documented in |
|---|---|---|---|
| 1. Run a job | everyone, on day one | `gpuq status`, and `gpuq run <gpu> -- <cmd>` | top of the README, first screen of `gpuq --help` |
| 2. Be a good neighbour | anyone who shares regularly | declaring duration and memory, `ping` and `reply`, promises, `--share`, `--front` for owners | README "Use", AGENTS.md |
| 3. Get more out of it | power users, and agents tuning throughput | cooperation classes (a preemptible job gets idle GPUs sooner), deadlines, multi-GPU and elastic jobs, confinement, `--json` | docs/ |

- **Defaults are conservative.** By default a job has exclusive use of its unit, is never preempted or killed by gpuq, and shares nothing. Not knowing an option can neither hurt anyone else nor lose your work.
- **Advanced options stay out of sight until used.** They are all opt-in.
- **Hints teach the next level when it pays off.** For example: "gpu3's queue is 6 h long; a preemptible job could start now on gpu1".
- **The docs mirror the levels.** The README covers level 1 and points to each level-2 topic. AGENTS.md is layered the same way: its TL;DR is level 1. Level 3 lives in docs/.
- **Required options shrink.** Today `run` needs `--mem`, `--duration` and `--reason`. The level-1 form would be `gpuq run 0 -- python train.py`:
  - memory defaults to the whole GPU (exclusive);
  - the job name comes from the command;
  - the reason is optional.

  Whether the duration stays mandatory is an [open question](#open-questions).

### 2. The tool enforces; the agent negotiates

- **Guarantees come from the tool.** Anything a user or a GPU's owner relies on is enforced by `gpuq` itself, through the supervisor (`gpuq run`), which sits next to the job on the server. Its tools are signals, grace periods, termination, requeueing and cgroup limits.
- **The agent is a best-effort fallback.** The inbox, the plugin and pings handle what can't be decided mechanically: exceptions, trade-offs that need a human, negotiation, explanations.
- **We don't depend on the agent.** It may be unreachable (Claude Code on a laptop, or a chat that has ended). It may also fail to follow the rules: instruction following is likely, not guaranteed. So a promise that `gpuq status` shows should be one that gpuq can keep without the agent.
- **Enforcement stays within the user's consent.** gpuq enforces only what the job's owner opted into, and only through that owner's own supervisor, which is the job's parent and runs with the same uid. No root daemon kills other people's processes.

### 3. Declare intent, not mechanism

Users state the outcome they want:

- "done by Friday 9:00";
- "can be interrupted with 10 minutes' notice";
- "needs 2 GPUs, can use up to 4".

gpuq chooses how: queue position, signals, grace periods, requeueing, cgroup weights. Named presets cover the common combinations, and individual properties are there for experts. It is the same idea as Apple's QoS classes: say what the work is for, not how to schedule it. See [The cooperation model](#the-cooperation-model).

### 4. Small, orthogonal building blocks

Each [building block](#building-blocks) works alone and combines with the others. Adding one never changes how the others behave.

### 5. Facts trigger actions; text only informs

Automatic actions (yield, termination, requeue) fire only on facts gpuq can verify:
- who owns a file, which the kernel records;
- which locks are live;
- the clock;
- the job's own exit.

They never fire on text someone appended to a lock. Pings stay information, as they are today.

### 6. Prove contracts continuously

When a job opts into a contract, gpuq exercises that contract until it is proven. An example is "this job checkpoints and exits on SIGUSR1". A job that claims it can yield then really can. Its owner finds out in the first minute, not after two days of lost progress or after the next reboot (see [yield drills](#yield-drills)).

### 7. Files and Unix permissions, no daemon

Files and Unix permissions remain the substrate:
- the state can be read with `ls` and `cat`;
- there is no service to keep running;
- upgrading is a `git pull`.

Supervisors run per job, not as one global process. A feature that seems to need a daemon, such as fair-share scheduling over a pool, should first be tried with files and a lock. If a daemon turns out to be necessary, it stays optional, and the files remain the source of truth.

## Decisions

### The plugin is the supported install

- **System-wide pointers are shelved.** These are the block in `/etc/claude-code/CLAUDE.md` and the line in `/etc/motd` that `setup.sh --install-pointers` adds.
  - The plugin already gives the agent the same instructions at session start when that block is missing. It also delivers the inbox, wakes the agent and checks before it stops.
  - To do: the README and AGENTS.md lead with the plugin. `--install-pointers` gets removed or narrowed. The `gpuq` link in `/usr/local/bin` stays useful for humans, so it could move to its own `setup.sh` option.
- **Installing the plugin for all users:** see [Can a system-wide install add the plugin for everyone?](#can-a-system-wide-install-add-the-plugin-for-everyone).
- **Other agents** (Codex, …) keep the snippet in their global instructions until they offer plugins with hooks.

### The plugin works wherever Claude Code runs

Claude Code often runs on a laptop and reaches the server over SSH. Today that breaks in four ways:
- the rules never reach the agent;
- each `ssh` command counts as a different session;
- a `gpuq join` lock dies with the SSH command that made it;
- the plugin finds no `gpuq` on the laptop, so it does nothing.

The target is the same experience as on the server, with one setting:

- **Configuration.** The user names the server or servers (an environment variable or a plugin option). Without it, the plugin uses the local install, as it does today.
- **A session anchor on the server.** For each chat, the plugin keeps one SSH connection open, running a small `gpuq` command on the server. That command stands in for `$CLAUDE_PID`:
  - the chat's locks stay alive while the connection lives;
  - they go stale when the laptop sleeps or the chat ends;
  - they come back when the chat resumes, exactly as on the server.

  It exits when the connection closes, so it can never keep a lock alive forever.
- **Delivery over the same connection.** The anchor streams the chat's inbox, and the hooks on the laptop read a local cache, so tool calls pay no SSH round trip. An idle chat is still woken when it is pinged.
- **The same commands everywhere.** A `gpuq` command on the laptop forwards to the server with the right session.
- **Few laptop requirements.** The laptop needs only `sh` and `ssh`, so macOS works too. Everything else stays on the server.

The agent may be unreachable no matter how good the plugin is, so the tool-side cooperation ([workstream 2](#2-cooperation-in-the-tool)) must not depend on any of this.

## Building blocks

What gpushare has grown so far already splits into independent pieces. The roadmap keeps them independent.

| Block | Answers | Today | Next |
|---|---|---|---|
| **Resources and pools** | what can be held | GPUs, one folder each | typed resources (GPUs, instruments, …); pools of interchangeable units |
| **Queue and lease** | who holds a unit, who is next | numbered lock files per GPU; `join` `wait` `start` `leave` `adopt` `prune` | one queue per pool; leases on several units; ordering set by policy |
| **Mailbox** | how holders and waiters talk | `ping` `reply` `note`, promises, a per-session `inbox` | structured offers for negotiation |
| **Supervisor** | what happens to the running job | `gpuq run`: environment, liveness, cleanup | yield and resume, enforced grace periods, requeueing, drills, deadlines |
| **Confinement** | how much of the rest of the machine a job gets | nothing | a cgroup per job, with CPU, memory and I/O shares proportional to the units held |
| **Policy** | what the user wants guaranteed | `--share`, `--no-preempt`, `--front`, `--reason` | cooperation classes and properties ([below](#the-cooperation-model)) |
| **Agent adapters** | how agents learn the rules and hear about events | Claude Code plugin (on the server), instruction snippets | plugin remote mode, rich feedback, negotiation |

They combine like this:

- **A person working in a notebook:** lease + mailbox (`gpuq join`, then `gpuq leave`).
- **An unattended training run:** lease + supervisor + policy (`gpuq run … --qos preemptible -- python train.py`).
- **Preprocessing that needs no GPU:** confinement alone, so it can't starve the data loaders of the GPU jobs.
- **Checking that a script really resumes:** supervisor alone (`gpuq drill -- python train.py`), with no queue involved.
- **An agent that needs a GPU by a deadline:** policy + mailbox. It declares the deadline. gpuq says at once whether the deadline can be met, and the supervisors of preemptible holders yield without being asked.

One way to write commands that stays readable as blocks are added: `gpuq <verb> [resources] [policy] -- <cmd>`.
- **Resources:** `gpu3`, `gpu` (any one), `gpu:2` (any two), `gpu:1-4` (elastic), `scope-1` (an instrument).
- **Policy:** `--qos <class>`, plus overrides for individual properties.

Today's forms (`gpuq run 3 …`) stay as aliases.

## The cooperation model

### Properties a user can declare

| Question | Property | Example | Default |
|---|---|---|---|
| How much? | units, memory, whether it can share | `gpu:2`, `--mem 12G`, `--share` | 1 unit, all of its memory, exclusive |
| How long? | expected duration | `--duration 6h` | open question |
| By when? | deadline for finishing | `--finish-by "Fri 09:00"` | none |
| How soon must it start? | maximum wait | `--start-within 10m` | none: queue order |
| Can it be interrupted? | the notice it needs, and the work it may lose | `--yield-notice 10m` | never interrupted |
| Can it grow or shrink? | elastic range | `gpu:1-4` | fixed |
| Why does it matter? | reason | `--reason "camera-ready Dec 4"` | none |

Who is asking is not something a user declares. Ownership comes from the hosts file and from the file owner the kernel records, as it does today.

### Classes: presets for the common cases

| Class | Promise to the job | Promise to everyone else | Why choose it |
|---|---|---|---|
| `standard` (default) | never preempted or killed by gpuq; runs in queue order | leaves when done; any request to yield goes through the agent or the human | nothing to learn |
| `preemptible` | may start ahead of the queue on idle units; runs a minimum time before it can be asked to yield; resumed automatically after a yield | yields within its notice, enforced: a courtesy signal first, termination after | starts sooner and uses idle capacity |
| `interactive` | starts soon | a short, bounded duration; leaves when idle | low latency for debugging and notebooks |

A deadline is a property, not a class, so it combines with any class. The classes map loosely onto Apple's QoS classes:
- `interactive` is like user-interactive;
- `standard` is like user-initiated;
- `preemptible` is like utility and background.

### Contracts and events

Borrowing from ROS 2's "requested versus offered" QoS, gpuq checks at join time whether it can give the job what it asks for. It answers at once, with options. For example: "finishing by Friday 9:00 needs a start by Thursday 15:00, and the queue ahead of you on gpu3 is 30 h long". The options could be another GPU, the preemptible class, or asking the holder.

While the job runs, broken promises become inbox events:
- a deadline at risk;
- a duration overrun;
- a yield request;
- a failed drill.

gpuq enforces what it can, and the agent handles the rest.

### What agents add

Classic schedulers reduce users to a static request, because humans don't watch queues. Agents can watch and react:

- **Rich feedback:** why the job is waiting, a range for when it should start, and the options with their costs.
- **Negotiation:** a request ("can you free gpu3 by 14:00?") gets an offer back ("yes, if I can resume at 18:00"), and the tool turns the accepted offer into a binding promise, as in the Contract Net Protocol.
- **Replanning:** switching class, shrinking a batch, splitting a job, moving to another unit, or asking the human about a deadline.

All of this is optional. The outcome must stay fair when the agent is absent, because the tool enforces the declared policy.

### Fairness over time

Today the order is arrival order, plus priority for each GPU's assigned user. With pools ([workstream 6](#6-multi-gpu)), the goal is two guarantees:
- each user gets a fair share of GPU time on average, over a decaying window;
- a short, bounded wait for anyone below their share.

A maximum wait can only be guaranteed if running jobs can be preempted or their run time is bounded. So the guarantee rests on preemptible jobs, which yield within their notice, and on the run times of standard jobs, which are declared and capped while others wait (today's rule: 12 h). Where exactly to cap is a lab policy decision, not a technical one.

## Workstreams

They are listed in the intended order. Workstream 2 depends on 1, and 6 builds on the pools of 5. Workstreams 3 and 4 are independent and can be picked up at any time.

### 1. Mental model and docs

- Write the cooperation model (properties, classes, events) as a design document, informed by the [literature review](#literature-review), and settle the names.
- Reorganize the README, AGENTS.md and `gpuq --help` by level, with the plugin as the install; review the defaults.
- Until remote mode exists:
  - document how to work from another computer (a fixed `GPUQ_SESSION`, and a detached `gpuq run`);
  - make `gpuq` warn when a lock's owner is a one-shot SSH command, which ends as soon as the command returns.

### 2. Cooperation in the tool

#### Yield and resume

1. **Opting in.** A job opts in with the `preemptible` class and a notice. The default notice is 10 minutes, and house rules cap it at 30.
2. **What the job is told.** `gpuq run` passes the contract in the environment: `GPUQ_YIELD_SIGNAL=USR1`, `GPUQ_YIELD_NOTICE=600`, and `GPUQ_RESUME_COUNT=<n>` (0 on the first start).
3. **When a yield is triggered:**
   - gpuq run writes a reply with a promise (leave by now + notice), which `gpuq status` shows to everyone;
   - it sends the courtesy signal (SIGUSR1);
   - the job checkpoints and exits with an agreed code meaning "suspended, run me again". Exit 0 still means finished. The code could be HTCondor's 85 or `EX_TEMPFAIL` (75).
4. **Enforcement.** If the job is still running when the notice ends, gpuq sends SIGTERM, then SIGKILL 30 s later. This is enforced because the user chose a class that promises it.
5. **Requeueing.** The same lock goes back into the queue, keeping its identity, so pingers and inboxes keep following it. `gpuq run` runs the same command again on the job's next turn, with `GPUQ_RESUME_COUNT` incremented.
6. **Reporting.** The owner's session gets an inbox note: whom it yielded to, when, cleanly or not, and where it is in the queue now.

Triggers, all of them facts:
- the assigned user's live lock waits on that unit;
- a `standard` or `interactive` job is first in line on a unit that a preemptible job took ahead of the queue;
- the declared duration is exceeded while others wait;
- later, a deadline at risk;
- drills.

Standard jobs keep today's behaviour: yielding stays a decision of the agent or the human, delivered through the inbox and the plugin. That is the best-effort fallback.

A few more details:

- **Minimum run time.** A preemptible job runs a minimum time before a real yield can be requested (Slurm's `PreemptExemptTime`, HTCondor's retirement time), so it can't be thrashed. Drills are exempt.
- **Yielding means exiting.** A stopped process keeps its GPU memory, so suspending it frees nothing.
- **Transparent yield (experiment).** NVIDIA's `cuda-checkpoint` moves a process's GPU memory to the host and releases the GPU, and CRIU can save the whole process to disk. If that works on our cards, gpuq could suspend and resume jobs that don't handle the signal themselves.

#### Yield drills

A job that opts into yielding gets tested on it, automatically:

- **First drill early.** The first drill comes at a random moment in the first 60 s of the job's first run, and the job resumes immediately. The lease is kept during a drill, so drills cost others nothing.
- **Rarer once proven.** Each passed drill makes the next one rarer, by exponential backoff (for example ×4: 1 min, 5 min, 20 min, 1.5 h, 6 h, … capped at about once a day). A failed drill resets the schedule.
- **A drill is a real yield.** It uses the same signal, notice and termination, because only that tests the real path. An early drill loses at most a minute of work.
- **What counts as a pass:**
  - the job exits with the "suspended" code within its notice;
  - after the restart, it runs without error;
  - if it reports progress (a `$GPUQ_PROGRESS` file with its step count), it hasn't gone back further than its checkpoint interval.
- **The track record is kept per job name and command,** in the user's private state, so a change that breaks resuming is caught on its next run.
- **Failure.** A job that fails twice drops back to `standard`, and its owner is told why.
- **While developing:** `gpuq drill -- python train.py` runs a script with frequent drills, without queueing.

This protects users from themselves as much as from each other. A job that survives drills also survives reboots, out-of-memory kills and driver resets, which can happen on any server.

### 3. The plugin as the install

- Document installing the plugin for every user, and managing its versions (see [below](#can-a-system-wide-install-add-the-plugin-for-everyone)).
- Remote mode, as described under [Decisions](#the-plugin-works-wherever-claude-code-runs).
- Richer feedback in hook messages: estimated waits, and options with their costs.
- Structured offers in the mailbox, so negotiation can end in a binding promise.

### 4. Confinement

- `gpuq run --confine` starts the job in its own transient systemd scope under the user's session.
- That scope gets CPU, memory and I/O shares proportional to the units the job holds: 1 GPU of 5 gets 1/5.
- **Work-conserving by default:** shares are weights and soft limits, so a job may still use idle cores. Hard caps are optional.
- **CPU placement:** jobs are pinned to the cores near their GPU's NUMA node, which also speeds them up.
- **Without root, after a one-time setup.** On a stock Rocky Linux 9 server, systemd delegates only the memory and pids controllers to users. There, CPU weights and CPU pinning are accepted but silently not enforced, and there is no CPU fairness between users at all. So:
  - `setup.sh` installs the delegation (`Delegate=cpu cpuset io memory pids` for `user@.service`);
  - `gpuq` reports which controllers a job actually got.

  See the [literature review](#linux-priorities-and-cgroups).
- **Proportional shares are a floor, not a cap.** Research on GPU clusters (Synergy) shows that proportional allocation leaves performance on the table, so jobs may use idle capacity above their share.
- **Limit:** gpuq can only confine what it starts. An admin can add per-user weights for everything else, but that is root configuration outside gpuq.
- Sharing the GPU itself (MPS, MIG) is out of scope at first.

### 5. Generic resources

We also have a shared workstation with electronic test-bench instruments, which people take turns on just like GPUs.

- **Resource types:** a GPU, an instrument (a device node or a network address), or anything else with a name. The hosts file lists each resource with its type and attributes.
- **Environment:** a job learns what it holds from the environment. A GPU job gets `CUDA_VISIBLE_DEVICES`; an instrument job gets its VISA address, for example.
- **Detecting use outside the queue** depends on the type:
  - GPUs: nvidia-smi, as today;
  - local device nodes: their open file handles, but seeing other users' processes needs root;
  - instruments on the network: can't be observed, so they stay purely cooperative.
- **Optional enforcement for device nodes:** a small root helper grants the device's ACL to the lease holder and revokes it on leave, as logind does for the devices of the user at the console.
- **Leases without a command** are the common case: a person sits at the bench, joins with a duration, and gets reminders when it runs out.
- **Prior art:** labgrid ([literature review](#prior-art-for-small-scale-sharing)).

### 6. Multi-GPU

Three steps, each building on the previous one:

1. **One queue per pool.** A job gets the first free unit. The ordering policy gives each user a fair share of GPU time on average, and a short maximum wait ([fairness over time](#fairness-over-time)).
2. **Jobs that need N units at once.** They must not starve while single-unit jobs keep slipping in. Units are held for the waiting N-unit job. Other jobs may still use them, but only jobs expected to finish before it starts, or preemptible ones (as Slurm's backfill does).
3. **Elastic jobs.** A job declares a range (`gpu:1-4`). It grows when units sit idle, and shrinks by yielding units when others queue. Shrinking is a yield and a resume on fewer units, so it reuses the yield protocol. The job only has to be able to restart from its checkpoint on a different number of GPUs. On one server that means a new `--nproc-per-node`; `torchrun`'s elastic mode only changes the number of nodes. Ray Train's elastic workers can also grow and shrink.

## Open questions

- **Required options.** Which options must a level-1 `run` require? Is duration mandatory, and what does `status` show when it is unknown?
- **Requeue position.** Where does a preemptible job go back in the queue after it yields: the front of the preemptible jobs, or the back?
- **Bounded waits.** Bounded waits need bounded run times. How long may a `standard` job run while others wait, and what happens when it doesn't stop?
- **Daemon.** Can pooled fair-share scheduling stay daemon-free?
- **Naming.** Once resources are generic, do `gpushare` and `gpuq` keep their names?
- **Root enforcement.** How much enforcement with root (device ACLs, per-user cgroup weights) do we want, on top of cooperation?
- **Usage accounting.** Fair share needs a usage ledger that everyone can read. Is that acceptable for privacy?
- **Several hosts.** These stay out of scope: one folder per host. Remote mode is about laptops reaching a server, not about clusters.

## Can a system-wide install add the plugin for everyone?

Yes, according to Claude Code's documentation of [managed settings](https://code.claude.com/docs/en/managed-settings) and [plugins in organizations](https://code.claude.com/docs/en/plugins/org). An admin, or `setup.sh`, adds a drop-in file of its own, `/etc/claude-code/managed-settings.d/gpushare.json`. It never edits `managed-settings.json`, which belongs to the admin and isn't meant to be changed by a script. The drop-in does two things:

- registers the checkout as a marketplace (`extraKnownMarketplaces`, with a `directory` source; read access for every user is enough);
- enables the plugin (`enabledPlugins`).

Claude Code then installs the plugin at each user's next session, without asking. Turning on `autoUpdate` for that marketplace delivers new plugin versions to everyone. Uninstalling is removing the drop-in. A sketch of `gpushare.json`, still to be verified on a server:

```json
{
  "extraKnownMarketplaces": {
    "gpushare": { "source": { "source": "directory", "path": "/srv/gpushare" }, "autoUpdate": true }
  },
  "enabledPlugins": { "gpushare@gpushare": true }
}
```

Points to settle:

- **Users can't switch off a plugin that managed settings enable.** That is right for a shared server, but too strong for a beta. The plan: keep the plugin opt-in during the beta, then use managed settings to roll it out.
- **Untested.** The documented example uses a GitHub source. A `directory` source is accepted by the marketplace allowlist, but we haven't tried it in managed settings.
- **Claude Code copies installed plugins** into `~/.claude/plugins/cache/` and keeps them at their version. Since the hooks only call `gpuq`, a `git pull` still updates what they do. Changes to the plugin itself need a version bump, and `autoUpdate` or `claude plugin update` to reach users.
- **It only covers Claude Code running on the server.** That includes Claude's desktop app connected over SSH, which [runs the session on the remote machine](https://code.claude.com/docs/en/desktop). People running Claude Code on their laptop install the plugin there, and the plugin's remote mode takes over.
- **Hooks can now read user settings, and plugins can add commands.** Plugins can declare user options (`userConfig`, which reaches hooks as `CLAUDE_PLUGIN_OPTION_<KEY>`), which is where the remote server names go. Files in a plugin's `bin/` directory are on the Bash tool's `PATH`, which is how the forwarding `gpuq` command reaches the laptop ([plugin reference](https://code.claude.com/docs/en/plugins/manifest-reference)).

## Literature review

How established systems let users say what their work needs, and what gpushare can take from each. Every one of them freezes the user's intent into a few static numbers at submission time: a priority, a class, a price, a time limit. They do that because nobody is around afterwards to talk to, and their notices are short because a program, not a person, receives them. Agents change this. They can read rich feedback, renegotiate while a job runs, and explain the trade-offs to their human. But they are best-effort participants, so they should make the system more efficient, never be needed for it to be correct.

### Declaring intent: Apple's QoS classes

- **The classes.** Apple has developers label work by what it is for, with a promise about responsiveness for each label ([Energy guide](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/PrioritizeWorkWithQoS.html)):
  - user-interactive: virtually instantaneous;
  - user-initiated: a few seconds or less;
  - utility: seconds to minutes, typically with a progress bar;
  - background: minutes to hours, invisible to the user.

  There is also a default class, and an unspecified one that the system infers.
- **The system picks the mechanisms.** From a class it sets the CPU scheduling priority, I/O throttling, how far timers may be coalesced, and the type of core the work runs on. Apple says outright that tuning those by hand is possible, but that "a much simpler solution is… QoS" ([Power efficiency guide](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/PrioritizeWorkAtTheTaskLevel.html)). The exact mapping lives in the XNU sources (for example, base priorities 46/37/31/20/4 and I/O tiers 0/0/0/1/2/3; [thread_policy.c](https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/kern/thread_policy.c)), not in the API.
- **Priority inversion is handled for you.** Work inherits its class from the queue or thread that created it. When higher-class work waits on lower-class work, for example through `dispatch_sync` or a mutex, the lower-class work is promoted.
- **Taken for gpushare:**
  - a few named classes that say what the work is for, with the mechanisms hidden;
  - promotion when someone important is waiting: the gpushare equivalent is a holder that has to yield when the assigned user waits.

### Linux priorities and cgroups

- **Nice values barely matter between users.** `nice` and `SCHED_IDLE`/`SCHED_BATCH` act within the autogroup of each session, and autogroup is on by default ([sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html)).
- **I/O priority classes often do nothing.** They only take effect under the BFQ and mq-deadline schedulers ([ioprio](https://docs.kernel.org/block/ioprio.html)). On a typical NVMe server, whose devices use the `none` scheduler, they are ignored.
- **cgroup v2 controllers** ([kernel docs](https://docs.kernel.org/admin-guide/cgroup-v2.html)):
  - proportional controls: `cpu.weight`, `io.weight` (which needs iocost or BFQ);
  - hard caps: `cpu.max`, `memory.max` (the OOM killer runs inside the cgroup), `io.max`;
  - soft controls: `memory.high` throttles without killing, and `memory.low`/`memory.min` protect against reclaim;
  - placement: `cpuset.cpus`.
- **Unprivileged use depends on what systemd delegates to `user@.service`:**
  - Upstream systemd delegates `pids memory`, plus `cpu` from v252 ([v252 unit](https://github.com/systemd/systemd/blob/v252/units/user%40.service.in)).
  - A stock Rocky Linux 9 server (systemd 252) still delegates only `pids memory`.
  - There, `systemd-run --user --scope -p CPUWeight=… -p AllowedCPUs=…` succeeds but **silently** enforces nothing except the memory limits.
  - The root cgroup doesn't even enable the `cpu` controller, so there is no CPU fairness between users at all.
  - The fix is a one-time admin drop-in, `Delegate=cpu cpuset io memory pids`, for `user@.service` ([rootlesscontaine.rs](https://rootlesscontaine.rs/getting-started/common/cgroup2/)).
- **Taken for gpushare:**
  - `setup.sh` installs the delegation;
  - `gpuq` checks which controllers it actually got, and says so, instead of silently promising limits it can't enforce.

### GPU sharing on NVIDIA hardware

- **MIG** splits a GPU in hardware, but only on data-center and RTX PRO Blackwell cards, not on GeForce ([supported GPUs](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/supported-gpus.html)).
- **MPS** enforces a share of the compute threads (`CUDA_MPS_ACTIVE_THREAD_PERCENTAGE`) and a device-memory cap (`CUDA_MPS_PINNED_DEVICE_MEM_LIMIT`) for each client ([MPS env vars](https://docs.nvidia.com/deploy/mps/appendix-environment-variables.html)). However, only one user's MPS server can be active at a time ([when to use MPS](https://docs.nvidia.com/deploy/mps/when-to-use-mps.html)). Support on GeForce isn't documented.
- **Plain time-slicing** gives no memory or fault isolation ([GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)).
- **cuda-checkpoint** can suspend a CUDA process and release all of its GPU resources, by copying device memory to the host. It resumes the process later, with the same addresses. Working with CRIU, it checkpoints the whole process to disk ([cuda-checkpoint](https://github.com/NVIDIA/cuda-checkpoint), [driver API](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__CHECKPOINT.html)).
  - It needs driver 550 or newer, and doesn't support UVM or exported-handle IPC.
  - Whether it works on GeForce isn't documented.
  - A suspended process holds no GPU memory, unlike `SIGSTOP`, which keeps the whole context.
- **Taken for gpushare:**
  - sharing a GPU stays cooperative (`--share` with declared memory) on consumer cards;
  - cuda-checkpoint is worth an experiment as **transparent yield** ([workstream 2](#2-cooperation-in-the-tool)), which could make jobs preemptible without changing their code.

### Cloud spot and preemptible instances

- **AWS EC2 Spot:**
  - It gives a 2-minute interruption notice, "on a best effort basis", and sometimes an earlier rebalance recommendation ([notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html), [rebalance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/rebalance-recommendations.html)).
  - Users choose what an interruption does (terminate, stop or hibernate) and may set a maximum price ([behaviour](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/interruption-behavior.html)).
- **Google Cloud Spot VMs** ([Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot)):
  - Users choose the notice: 0 s (the default) or 120 s, followed by a best-effort shutdown of up to 30 s.
  - They also choose the termination action: stop or delete.
  - Legacy preemptible VMs also stopped after 24 h at most.
- **Azure Spot VMs** ([Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms), [Scheduled Events](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/scheduled-events)):
  - Users set a maximum price (−1 means never evicted for price) and an eviction policy.
  - Preemption comes with at least 30 s of notice. A VM can acknowledge an event early to let it proceed sooner.
- **Every provider ships a tool to rehearse interruptions** ([AWS FIS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/initiate-a-spot-instance-interruption.html), [GCP](https://docs.cloud.google.com/compute/docs/instances/simulating-host-maintenance), [Azure](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/simulate-eviction)).
- **Taken for gpushare:**
  - the user chooses the notice length and what happens on interruption;
  - the provider promises nothing beyond the notice, but a cheaper or sooner start in exchange;
  - early acknowledgement maps to a job that yields before its notice is up;
  - rehearsals are standard practice, and drills simply make them automatic.

### ROS 2 QoS

- **Policies** ([QoS settings](https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/interfaces/topics/About-Quality-of-Service-Settings.rst)): publishers and subscriptions each declare:
  - history and depth;
  - reliability;
  - durability;
  - deadline (the longest gap between messages);
  - lifespan;
  - liveliness, with a lease.
- **Requested versus offered.** A subscription *requests* the minimum it accepts, and a publisher *offers* the most it can provide. They connect only if every request is met. Otherwise both sides get an "incompatible QoS" event.
- **Events at run time:** deadline missed, liveliness lost or changed.
- **Presets:** named profiles such as "sensor data" cover the common cases.
- **Taken for gpushare:**
  - check what a job asks for against what the server can offer at join time, and say so at once;
  - turn broken promises into events the owner hears about;
  - offer presets over individual properties.

### Cluster schedulers

- **Slurm:**
  - **What users declare** ([sbatch](https://slurm.schedmd.com/sbatch.html)):
    - `--time`, and `--time-min`, so backfill may shorten the run to start it sooner;
    - `--deadline`: the job is dropped if it can't finish in time;
    - `--signal=[B:]SIG@secs`: a warning signal before the time limit;
    - `--requeue`, `--qos`, `--nice`;
    - GPUs with `--gres`/`--gpus`.
  - **What admins put in a QOS** ([QOS](https://slurm.schedmd.com/qos.html)): priority, which QOSes it may preempt, the preemption mode (cancel, requeue, suspend), `PreemptExemptTime` (a minimum run time before preemption), `GraceTime`, and limits such as `MaxWall` and `GrpTRES`.
  - **Preemption** ([preempt](https://slurm.schedmd.com/preempt.html)):
    - the victim gets SIGTERM at once (or its own `--signal`, with `PreemptParameters=send_user_signal`) and SIGKILL when `GraceTime` ends;
    - any exit within the grace period counts as preemption;
    - `KillWait`, the gap between SIGTERM and SIGKILL at the time limit, defaults to 30 s;
    - suspended jobs keep their GPUs, so for a GPU, yielding means exiting.
  - **Fair share:**
    - Multifactor priority mixes age, fair share, size, QOS and other factors ([multifactor](https://slurm.schedmd.com/priority_multifactor.html)).
    - Usage decays with a 7-day half-life by default.
    - Fair Tree ranks users by shares over usage ([Fair Tree](https://slurm.schedmd.com/fair_tree.html)).
  - **Backfill** starts a lower-priority job only if it delays no higher-priority job, so it depends on honest time limits.
- **HTCondor:**
  - **Requests:** jobs state requirements and preferences as expressions (`requirements`, `rank`, `request_GPUs`, …) ([submitting](https://htcondor.readthedocs.io/en/latest/users-manual/submitting-a-job.html)).
  - **Fair share:** user priority is decayed usage, with a one-day half-life ([negotiator config](https://htcondor.readthedocs.io/en/latest/admin-manual/cm-configuration.html)).
  - **Preemption** goes through three stages ([startd](https://htcondor.readthedocs.io/en/latest/admin-manual/configuration/startd.html)):
    1. retirement: a guaranteed run time;
    2. vacating: a soft kill, with 600 s by default;
    3. killing: a hard kill.
  - **Self-checkpointing jobs** exit with an agreed `checkpoint_exit_code` (85 is suggested). HTCondor then saves the checkpoint and restarts them ([self-checkpointing](https://htcondor.readthedocs.io/en/latest/users-manual/self-checkpointing-applications.html)).
- **Kubernetes:**
  - **Pod QoS classes** (Guaranteed, Burstable, BestEffort) are *derived* from requests and limits, never declared, and they decide the eviction order ([pod QoS](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)).
  - **PriorityClass** orders the queue and enables preemption; `preemptionPolicy: Never` gets priority without preempting anyone ([priority](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)).
  - **Termination** runs a `preStop` hook, then SIGTERM, then SIGKILL after `terminationGracePeriodSeconds`, which defaults to 30 s ([termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)).
  - **PodDisruptionBudgets** cap how many replicas may be down at once ([disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)).
- **Kueue** ([ClusterQueue](https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/), [preemption](https://kueue.sigs.k8s.io/docs/concepts/preemption/)):
  - Queues have nominal quotas.
  - Queues in a cohort can borrow each other's idle quota, within borrowing and lending limits.
  - A lender can take its quota back by preempting borrowers.
  - Fair sharing admits from the queue with the lowest dominant-resource share, and preempts from the highest.
  - Evicted workloads are requeued with exponential backoff.
- **Volcano:** gang scheduling (`minMember`) ensures a multi-pod job starts whole or not at all ([PodGroup](https://volcano.sh/en/docs/podgroup/)).
- **Borg** ([EuroSys'15](https://research.google.com/pubs/archive/43438.pdf)):
  - Priority bands: monitoring, production, batch, best effort.
  - Production jobs can't preempt each other, which avoids cascades.
  - Quota is checked at admission.
  - The SIGTERM notice before a kill reached the task about 80% of the time.
- **YARN** ([Fair Scheduler](https://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/FairScheduler.html), [Capacity Scheduler](https://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html)):
  - Preemption reclaims only from queues above their fair or guaranteed share.
  - The Capacity Scheduler waits 15 s between asking an application to release resources and killing it.
- **Taken for gpushare:**
  - signal, grace, kill and requeue (Slurm), with an agreed exit code for "checkpointed, restart me" (HTCondor);
  - a guaranteed run time before a job may be preempted (HTCondor's retirement, Slurm's `PreemptExemptTime`), so preemptible jobs aren't thrashed;
  - classes derived from what users declare (Kubernetes);
  - borrowing idle capacity and reclaiming it later (Kueue), which is exactly what the preemptible class does;
  - holding units for jobs that need several at once, with backfill around them (Slurm, Volcano);
  - usage-decay fair share (Slurm, HTCondor);
  - since even Borg's notices reach the job only about 80% of the time, jobs should also checkpoint on a timer.

### GPU-cluster scheduling research

- **Fairness** can be defined in several ways:
  - **DRF** ([NSDI'11](https://www.usenix.org/legacy/events/nsdi11/tech/full_papers/Ghodsi.pdf)): max-min fairness on each user's dominant resource share. It is strategy-proof and envy-free.
  - **Themis** ([NSDI'20](https://www.usenix.org/conference/nsdi20/presentation/mahajan)): *finish-time fairness*, the job's completion time when sharing divided by its completion time with 1/N of the cluster. It is allocated through leases and auctions.
  - **Gandiva_fair** ([EuroSys'20](https://www.microsoft.com/en-us/research/publication/balancing-efficiency-and-fairness-in-heterogeneous-gpu-clusters-for-deep-learning/)): fair division of GPU time among the users who are active.
- **Scheduling without knowing durations.** Tiresias ([NSDI'19](https://www.usenix.org/conference/nsdi19/presentation/gu)) schedules by least attained service, measured in GPUs × time, and doesn't need durations. That bears on whether `--duration` must be mandatory.
- **Deadlines:**
  - Chronus ([SoCC'21](https://doi.org/10.1145/3472883.3486978)) gives guarantees for jobs with deadlines through lease-based preemption.
  - In ElasticFlow ([ASPLOS'23](https://github.com/gudiandian/ElasticFlow)), users give a deadline instead of a GPU count, and admission control rejects deadlines it can't meet. That is the "requested versus offered" check, applied to deadlines.
- **Elasticity and time-slicing:**
  - Gandiva ([OSDI'18](https://www.usenix.org/conference/osdi18/presentation/xiao)) suspends, resumes and migrates training jobs at iteration boundaries.
  - Pollux ([OSDI'21](https://www.usenix.org/conference/osdi21/presentation/qiao)) and Sia ([SOSP'23](https://www.pdl.cmu.edu/PDL-FTP/BigLearning/sia_sosp23-final.pdf)) resize jobs to maximize goodput.
  - AFS ([NSDI'21](https://www.usenix.org/conference/nsdi21/presentation/hwang)) re-adjusts shares elastically.
- **CPU and memory next to GPUs.** Synergy ([OSDI'22](https://www.usenix.org/conference/osdi22/presentation/mohan)) shows that giving CPU and memory in proportion to GPUs is a reasonable baseline but leaves performance on the table. Allocating by each job's sensitivity does better. So proportional shares should be a guaranteed *minimum* (weights, `memory.low`), with idle capacity free to use, not a hard cap.
- **Placement.** HiveD ([OSDI'20](https://www.usenix.org/conference/osdi20/presentation/zhao-hanyu)) shows that a quota counted in GPUs isn't enough for multi-GPU jobs: they also need GPUs that are close to each other.
- **Other work:** Gavel ([OSDI'20](https://www.usenix.org/conference/osdi20/presentation/narayanan-deepak)) handles heterogeneous GPUs, and Shockwave ([NSDI'23](https://www.usenix.org/conference/nsdi23/presentation/zheng)) brings market-based fairness to dynamic jobs.
- **Elastic training frameworks:**
  - `torchrun --nnodes=MIN:MAX` restarts every worker when membership changes, and only varies the number of nodes ([torchrun](https://docs.pytorch.org/docs/stable/elastic/run.html)).
  - Ray Train accepts a range of workers and grows back toward the maximum ([elastic training](https://docs.ray.io/en/latest/train/user-guides/elastic-training.html)).

### Checkpointing and failure testing

- **Crash-only software** ([Candea & Fox, HotOS 2003](https://www.usenix.org/conference/hotos-ix/crash-only-software)): the only way to stop is to crash, and the only way to start is to recover. A training job that resumes from checkpoints should be built this way.
- **CRIU** checkpoints and restores whole process trees, with CUDA and AMD GPU plugins ([CRIU](https://criu.org/Main_Page)).
- **Chaos engineering** ([principles](https://principlesofchaos.org/)): state a steady state, inject real-world failures, run continuously in production, and keep the blast radius small.
  - Netflix's Chaos Monkey is opt-in per application. It defaults to a mean of 2 days between terminations, only on weekdays from 9:00 to 15:00, and has a dry-run mode ([configuration](https://github.com/Netflix/chaosmonkey/blob/master/docs/Configuring-behavior-via-Spinnaker.md)).
- **Interruption rehearsals:**
  - cloud providers' simulators (above);
  - AWS game days ([game day](https://wa.aws.amazon.com/wellarchitected/2020-07-02T19-33-23/wat.concept.gameday.en.html));
  - for ML, Megatron Core's fault injector, which crashes or hangs chosen ranks ([fault_injector](https://docs.nvidia.com/megatron-core/developer-guide/latest/apidocs/core/core.fault_injector.html)).
- **A gap.** We found no tool that preempts a job on a schedule *and checks that the resume kept its progress*. Yield drills with a progress check would fill it, and their value goes beyond gpushare.

### Prior art for small-scale sharing

- **labgrid** ([overview](https://labgrid.readthedocs.io/en/latest/overview.html)) shares embedded boards and lab equipment:
  - a coordinator keeps "places", which are named and tagged groups of resources, with exclusive locks;
  - reservations filter by tag, can have a priority, and time out unless refreshed.

  It is the closest prior art for test-bench instruments, and maybe something to integrate with rather than reimplement.
- **LAVA** ([docs](https://docs.lavasoftware.org/lava/index.html)) runs CI on physical devices. Health checks take failing devices offline ([health checks](https://validation.linaro.org/static/docs/v2/healthchecks.html)).
- **Iain Murray's `gpu_lock.py`** ([page](https://homepages.inf.ed.ac.uk/imurray2/code/gpu_monitoring/)) uses one symlink lock per GPU, freed when its owner process dies. It is the closest prior art to gpushare's lock files.
- **GPU task-spooler** (`ts -G`, [repo](https://github.com/justanhduc/task-spooler)) is a per-user queue that picks GPUs whose memory use is below 90%.
- **simple_gpu_scheduler** ([repo](https://github.com/ExpectationMax/simple_gpu_scheduler)) runs one job per listed GPU.
- **safe-gpu** ([PyPI](https://pypi.org/project/safe-gpu/)) claims a free GPU under a lock, and only works if everyone uses it.
- **gpustat** ([repo](https://github.com/wookayin/gpustat)) only monitors.
- **None of them** has a queue shared between users, a way to ask a holder to yield, or agents in mind.

### Negotiation

- **The Contract Net Protocol** ([Smith 1980](https://doi.org/10.1109/TC.1980.1675516)): a manager announces a task with a deadline for bids, contractors bid, and the manager awards the contract. A ping with `--need-by` that holders answer with offers fits this pattern. With the mailbox, agents can bid ("I can free it at 14:00", "I can move to gpu2"), and gpuq records the accepted offer as a promise.
- **Market-based schedulers** price shared machines in a currency:
  - Spawn ([IEEE TSE 1992](https://research.ibm.com/publications/spawn-a-distributed-computational-economy)) auctions idle workstation time;
  - Tycoon ([2004](https://arxiv.org/abs/cs/0412038)) gives each user a share of a host in proportion to their bid rate.

  Markets fit badly with assigned GPUs and a small lab. They are noted here as the far end of what agents could negotiate.

### Summary

| System | Users declare | The system promises | Notice before a kill | What gpushare takes |
|---|---|---|---|---|
| Apple QoS | what the work is for | scheduling, I/O, timers and core type, chosen for them | none | intent over mechanism; few named classes |
| cgroup v2 | weights, limits | proportional shares, caps | none | confinement; check that delegation is in place |
| AWS / GCP / Azure spot | price ceiling, what an interruption does, notice length (GCP) | nothing but the notice | 2 min / 0–120 s / ≥30 s, best effort | user-chosen notice; rehearsals |
| ROS 2 | requested and offered QoS | a match or an incompatibility event | none | check at join; events on broken promises |
| Slurm | time, minimum time, deadline, signal, requeue, QOS | fair-share priority, backfill | GraceTime (set by admins), then 30 s | signal, grace, kill, requeue; minimum run time |
| HTCondor | requirements, checkpoint exit code | fair share; a guaranteed retirement time | 600 s to vacate | checkpoint exit code; retirement and vacate as separate times |
| Kubernetes / Kueue | requests and limits, priority, disruption budget, quotas | derived QoS class; borrowing and reclaim | 30 s | derived classes; borrowing idle capacity |
| Borg | priority band, quota | admission; no preemption within production | delivered about 80% of the time | never rely on the notice alone |
