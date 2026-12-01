# Patient Zero: finding the source of an outbreak on a network

An outbreak spreads through a contact network. Later we can see who is infected, but not who started it. Can we work backwards to the source?

**Short answer.** Replaying the outbreak by simulation (approximate Bayesian computation, ABC) finds the source better than "find the middle" shortcuts, and is not fooled by hubs. Its advantage is largest on scale-free networks; on small-world networks the simple Jordan centre is nearly as good. Once people recover, knowing *who has recovered* matters more than knowing who is sick now: it keeps ABC near rank 3–5 across every recovery rate and latent period tested, while current-case data alone drifts towards random guessing.

## Setup

- **Networks** of about 85 nodes: random (Erdős–Rényi, ER), scale-free with hubs (Barabási–Albert, BA) and small-world (Watts–Strogatz, WS).
- **Spread:** discrete-time SI, SIR and SEIR. Each infectious node infects each susceptible neighbour with probability β = 0.3 per step. Recovery happens with probability γ per step; in SEIR, an exposed (latent, invisible) node becomes infectious with probability σ per step, so the latent period averages 1/σ steps.
- **Observation:** we look once 30% of the network has been infected (SIR, SEIR: once 30% is visibly infected or recovered).
- **Estimators:**
  - **Jordan centre:** the node whose farthest infected node is closest, i.e. the middle of the outbreak.
  - **Rumor centrality** (Shah & Zaman): the node from which the outbreak could have unfolded in the most orders, computed on a BFS tree since the networks have cycles.
  - **ABC:** start simulated outbreaks from each candidate and weight it by how closely they reproduce the observed outbreak (Jaccard similarity J, weight e^((J−1)/0.12)).
- **Score:** the **rank** of the true source in each method's list (1 is perfect, ties share the average rank). Random guessing ranks it about halfway down the candidate list.
- **Statistics:** SIR and SEIR use 200 independent outbreaks per setting (network and source re-drawn each time) and report medians with 95% bootstrap confidence intervals. SI uses 100 outbreaks for the main comparison and 300 for the hub test.

Simulation-based source detection has been studied before (e.g. Antulov-Fantulin et al., 2015). This project reproduces the standard estimators and stress-tests them: hub-adjacent sources, recovery, hidden latent periods and a misspecified infection rate.

## SI: nobody recovers

Infected people stay infected, so the outbreak is a full record of what happened. Median rank, 100 outbreaks per network:

| network | random | Jordan | Rumor | ABC |
|---|---|---|---|---|
| ER | 18 | 8 | 5 | **3** |
| BA | 16 | 12 | 11 | **4** |
| WS | 14 | 3 | 4 | **3** |

On WS, ABC's top guess is on average 1.0 hop from the true source.

**Hubs fool the shortcuts.** On the scale-free network, we also placed the source on a quiet node two steps from the biggest hub (300 outbreaks each):

| method | rank (random source) | rank (source near hub) | guesses the hub |
|---|---|---|---|
| Jordan | 13 | 17 | 21–22% |
| Rumor | 13.5 | 21, worse than random | 38–42% |
| ABC | 4 | 5 | 1% |

Once the hub is infected, the outbreak looks centred on it, so methods that look for the middle pick the hub. ABC simulates the dynamics: outbreaks that start at a hub grow fast and wide, which does not match what we see, so it rejects the hub. ABC also stays at rank 3–4 when its assumed infection rate is wrong by a factor of 2.

## SIR: people recover

Infected people now recover and stop spreading. The source was infected first, so with fast recovery it has usually recovered by the time we look. We compare three kinds of data:

- **current cases:** only who is sick now;
- **ever infected:** everyone who has had it, without saying who recovered;
- **labelled:** who is sick and who has recovered.

ABC median rank with fast recovery (γ = 0.3), 200 outbreaks:

| data | BA (random) | WS (random) |
|---|---|---|
| current cases | 36 (43) | 19 (43) |
| ever infected | 9 (16) | 9 (14) |
| labelled | **4** (16) | **5** (14) |

On scale-free networks, current cases alone barely beat guessing. Labelling who has recovered fixes it, and the labels matter, not just the larger infected set: on WS, ABC with the unlabelled set (rank 9) does worse than the Jordan centre (6.5), while with labels it reaches 5. Recovered people were infected early and sit near the source; sick people sit at the edge, so the split carries timing information.

Across recovery rates on BA (γ = 0 to 0.3), labelled ABC stays at rank 4–5 (top 5 in 55–61% of outbreaks) while current-case ABC degrades from 5 to 36. With labels, ABC beats the Jordan centre in 74–80% of BA outbreaks but only 52–61% of WS outbreaks.

## SEIR: a hidden latent period

Newly infected people first pass through a latent stage where they cannot infect anyone and tests do not catch them. With longer latent periods, up to 43% of the outbreak was invisible and the source was almost never still infectious.

ABC median rank with labelled data, 200 outbreaks per setting:

| latent period | BA, γ = 0.1 | BA, γ = 0.3 | WS, γ = 0.1 |
|---|---|---|---|
| ~1 step | 3 | 4.5 | 3 |
| ~2 steps | 3 | 4 | 3 |
| ~5 steps | 3 | 5 | 3 |
| random guess | 14–15.5 | 13.5–15 | 13.5–14 |

ABC holds rank 3–5 at every latent period. With current cases only, both ABC and the Jordan centre slide towards random as the latent period grows; on BA with fast recovery and a 5-step latent period they are indistinguishable from random (38 and 42 vs 43).

ABC survives because people in the latent stage have not infected anyone yet: hiding them trims the outer edge of the outbreak and leaves its core, where the source is, intact. As in SIR, the edge over Jordan is large on BA (beats it in 72–80% of outbreaks) and small on WS (50–66%).

## Takeaways

1. Simulating how the outbreak actually spreads beats shortcuts that look for the middle, most clearly on scale-free networks.
2. Hubs hijack the shortcuts; simulation is not fooled.
3. To trace an outbreak back, data on who has recovered matters more than current case counts, because it carries timing information.
4. A hidden latent period does not break simulation-based inference, since it only hides the outbreak's edge.

## Limitations and next steps

- Small networks (~85 nodes): ABC needs dozens of simulated outbreaks per candidate, so its cost grows quickly with network size.
- ABC is given the true recovery and latency rates; only the infection rate was tested for misspecification. Misspecified latency is the natural next test.
- A single snapshot in time; real surveillance gives partial, noisy, time-stamped data.

## Notebooks

- `PatientZero-SI.ipynb`: SI model, animations, main comparison, hub test, wrong infection rate.
- `PatientZero-SIR.ipynb`: SIR with three kinds of observation data.
- `PatientZero-SEIR.ipynb`: SEIR with hidden latent stage.

## References

- D. Shah and T. Zaman, "Rumors in a network: who's the culprit?", *IEEE Transactions on Information Theory* 57 (2011).
- N. Antulov-Fantulin, A. Lančić, T. Šmuc, H. Štefančić and M. Šikić, "Identification of patient zero in static and temporal networks: robustness and limitations", *Physical Review Letters* 114, 248701 (2015).
