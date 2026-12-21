![FRONTIER by Barbier — a vehicle route and a circulant weighing matrix](https://github.com/frontier-by-barbier/.github/raw/main/profile/frontier.svg)

We build algorithms for vehicle routing and study which circulant weighing matrices can exist. We publish routes, mathematical arguments and verification code so others can check the results. We use OpenAI Codex to help develop algorithms and test computations.

**[Check a route](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/main/contributions/2026-12-18-issue-7.json) · [Explore the matrix atlas](https://github.com/frontier-by-barbier/frontier-circulant-matrices/blob/main/atlas.csv) · [Propose a study](https://github.com/frontier-by-barbier/.github/issues/new?template=collaboration.yml)**

## For dispatch and planning teams

[**Explore FRONTIER Routing Lab**](https://huggingface.co/spaces/Luix23/frontier-routing-lab) · Compare five plans for 100 to 1,000 stops. Keep each driver's customers fixed or allow reassignment. Export the plans and check the totals with a separate Python script.

[**Try Route Check in your browser**](https://huggingface.co/spaces/Luix23/route-check) · Change a deadline, remove a stop or overload a van. Compare both clocks in a CSV file. The demo uses a synthetic example and needs no customer data.

Can a delivery be on time under one clock and late under another? On a modified Solomon R111 route, the same stop receives arrival times of 197.7 and 198.027 (rounded for display) against a deadline of 198. [Reproduce the comparison](https://github.com/frontier-by-barbier/.github/tree/main/pilot-tests#travel-time-at-a-delivery-deadline).

We’re looking for a planning team to check one rule on a public or synthetic route. Pick a deadline and tell us how your system rounds travel times. We can compare the first stop where the two verdicts disagree. [Propose a public test](https://github.com/frontier-by-barbier/.github/issues/new?template=collaboration.yml) or [contact Luis](https://ai.lounge.ai/@luisbarbier). Please keep customer and fleet data out of public issues.

## Research and evidence

| Project | Result | Review status |
| :--- | :--- | :--- |
| [MAMUT · Poryos2026](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/main/CHANGELOG.md) | 505 verified improvements, followed by 205 duration improvements across 22 base instances on overlapping targets | Accepted by MAMUT |
| [Circulant weighing matrices](https://github.com/frontier-by-barbier/frontier-circulant-matrices) | 424 nonexistence results and 7 cases with only improper solutions in the computational atlas | Preprint, external review pending |
| [Hypergraph partitioning](https://github.com/ABKGroup/HypergraphPartitioning/pull/4) | 211 proposed improvements across 57 hypergraphs | Submitted for review |

### How to check a routing result

The first set covers [55 capacitated routing instances](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/dc03cf8ae4aaa6139ba4e0c116e32b4cdb495b22/contributions/2026-12-18-issue-4.json) and [450 further improvements](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/blob/dc03cf8ae4aaa6139ba4e0c116e32b4cdb495b22/contributions/2026-12-18-issue-5.json). The [follow-up record](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/issues/7) tracks changes to the routes and their durations. Compare each plan with the baseline at its recorded revision. The two sets overlap, and [later submissions](https://github.com/ANR-MAMUT/MAMUT-routing-Poryos2026/pull/6) have improved some values.

MAMUT [credits Luis Barbier](https://github.com/ANR-MAMUT/MAMUT-routing/blob/641efbb374508ee36a4ef403959d52f020335732/AUTHORS.md#L43) for the submissions. Florian Rascoussier retains authorship of 39 transferred plans in the first set. The follow-up credits Adrien Pichon for 44 reused plans.

### How to check a matrix result

The banner shows a small example. Start with `−1 1 1 0 1 0 0` and shift it one place to the right for each new row. Every row has squared length four, and any two different rows have dot product zero. For larger orders, see the [projection method](https://github.com/frontier-by-barbier/frontier-circulant-matrices/blob/main/method.md) and [verification instructions](https://github.com/frontier-by-barbier/frontier-circulant-matrices).

[Reproduce 18 additional matrix cases](https://github.com/frontier-by-barbier/frontier-circulant-matrices/tree/main/review-2026-12-19) from source. Our local checks exclude all matrices in 13 cases and proper matrices in five more. We welcome independent verification.

For a single case, start with the [CW(182,144) preprint](https://doi.org/10.5281/zenodo.25477630) and its [Python checker](https://github.com/frontier-by-barbier/cw-182-144). [Luis Barbier’s ORCID record](https://orcid.org/0009-0008-0274-1108) lists the preprint. For graph benchmarks, the [submission branch](https://github.com/frontier-by-barbier/HypergraphPartitioning/tree/frontier/ucsd-partitions-2026-12) contains our candidate partitions.

## Work with us

We welcome independent reruns, alternative proofs and comparisons on public datasets.

[Report a discrepancy](https://github.com/frontier-by-barbier/.github/issues/new?template=verification.yml) · [Propose a collaboration](https://github.com/frontier-by-barbier/.github/issues/new?template=collaboration.yml)

Issues are public. Please leave out personal details, credentials and confidential data.
