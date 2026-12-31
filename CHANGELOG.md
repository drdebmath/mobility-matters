# Changelog

What changed in each version of the atlas, newest first. Versions are dated; the website
footer and the book's title page show the current one.

## 2026-12-31 — Faulty robots and a moving target, randomized cycle exploration

### Site and book

- **DOI.** The atlas has a DOI, [10.5281/zenodo.25822028](https://doi.org/10.5281/zenodo.25822028),
  archived on Zenodo; it names all versions. The Cite dialog, the about page and the book's title
  page show it.
- **New simulators on three problem pages.** *BFS tree by agents*: the tree grown layer by layer
  from a known root, and with the root elected first. *Maximal independent set by agents*: agents
  that start on one node compute a maximal independent set. *Universal pattern formation*: ten
  robots activated one at a time form a star.

### New settings and results

- **Moving-target search, $k$ robots with $f$ crash faults, target moving away at known speed
  $u$.** New setting. Kranakis determines the optimal deterministic ratio exactly: 1 if
  $k \ge 2f+2$, and otherwise
  $1+2\rho^{\rho}(\rho-1)^{1-\rho}(1+u)^{\rho-1}/(1-u)^{\rho}$ with $\rho = 2(f+1)/k$. At $u = 0$
  this is the ratio of linear search with crash faults. The case of one robot proves in full the
  ratio $(3+u)^2/(1-u)^2$ of Alpern and Gal, which the atlas had only as reported; that setting
  stays a draft. A preprint.
- **Online exploration, weighted cycles, randomized agent.** Andriambolamanana, Hązła and
  Tinaharimanjaka show that RandHeavyTest with parameter $1/2$ is about $1.3031$-competitive,
  from $1.3144$, and about $1.2679$-competitive on cycles without a heavy edge. Its own ratio is
  at least about $1.2922$. The general lower bound $1.1155$ is unchanged. A preprint.

### References

- **New further reading (all preprints).**
  - **Patrolling.** Chen, Hung and Rossmanith prove the cyclicity conjecture of Afshani et al.:
    fixed teams equally spaced on shortest tours attain the optimal latency for any number of
    robots.
  - **Exploration.** Komusiewicz, Majumdar, Morawietz and Sommer: exploring an always-connected
    temporal graph is NP-hard already when the underlying graph is a tree plus one edge, which
    answers a question of Bodlaender and van der Zanden.

## 2026-12-23 — Rendezvous on the line, temporal exploration

### New settings and results

- **Symmetric rendezvous search, line at known distance.** The value is now enclosed in
  $4.2506665 < V < 4.2506685$, from $4.2504196 < V < 4.2506745$. The lower bound is from the
  fourth version of Alpern, Du, Han and Leone and the upper bound from Georgiou, who found his
  bounds independently and also shows that uniform draws from finite families of movements
  approach $V$. Both are preprints with computer-checked certificates that were not re-run.
- **Exploration, temporal graphs with known schedule.** Meintrup explores every always-connected
  temporal graph in $O(\overline{\Delta}n\log^3(1+n/\overline{\Delta}))$ steps, where
  $\overline{\Delta}$ is the average temporal maximum degree. This is within a factor
  $O(\log^2(1+n/\Delta))$ of Carnevale's lower bound, and gives $O(n\log^3 n)$ for bounded degree
  and for planar underlying graphs (from $O(n^{3/2}\sqrt{\log n})$). A preprint.

### References

- **New further reading (all preprints).**
  - **Exploration.** Erlebach, Marica and Thielen: an exact algorithm for fastest temporal
    exploration parameterised by the structure of the underlying graph, which refutes the
    maximality part of a conjecture of Aaron and coauthors.
  - **Online exploration.** Higashikawa and Okayama: with two searchers the optimal competitive
    ratio on unicyclic graphs with metric weights is 2.
  - **Leader election by particles.** Artmann, Kokkou, Michail, Padalkin and Rosenbaum: limits
    and fast algorithms for leader election with reconfigurable circuits on arbitrary graphs.
  - **Patrolling.** Chen, Hon, Hung and Yang: exact patrol schedules for $k$ robots on trees.
  - **Centralised transformations.** Nöllenburg, Parada, Sorge and Wulms: shortest
    reconfiguration is W[1]-hard for cubes and fixed-parameter tractable for squares.
- **New further reading (peer reviewed).** **Linear search.** Coleman, Ivanov, Kranakis, Krizanc
  and Morales-Ponce (TCS; SIROCCO 2025): with $q$ search modes, of which only one detects the
  target, the optimal competitive ratio is known exactly for every $q$.
- **Published version.** Chakraborty, Goswami and Ghosh, min-max gathering on the infinite grid:
  now cited as the *Theoretical Computer Science* article.

## 2026-12-16 — Symmetric rendezvous search, consensus by particles

### New problems

- **Symmetric rendezvous search** (search, evacuation and patrolling). Two identical robots that
  share no labels and no orientation use the same randomised strategy to meet as soon as
  possible. Four settings:
  - $n$ locations: for large $n$ the least expected meeting time lies between $0.8115\,n$ and
    $0.8285\,n$ (Du), below the $0.8289\,n$ of the Anderson–Weber strategy. Cembrano, Fischer
    and Klimm independently show that this strategy is not asymptotically optimal.
  - The line at known distance $L$: $4.2504196 < V < 4.2506745$ for the value $VL/2$, which
    refutes the conjecture $V = 17/4$ (Alpern, Du, Han and Leone).
  - The line with oblivious self-distance strategies: $\Theta(L^2)$ (Georgiou, Gravel, Kapusin
    and Mandic, ISAAC 2026).
  - The circle of circumference $C$: between $0.657242\,C$ and $0.723635\,C$; coin-half-tour,
    with $3C/4$, is not optimal (Du).
  The four December results are preprints, and their numerical bounds rest on computer-checked
  certificates that were not re-run. The papers moved here from the further reading of
  *Rendezvous*.
- **Consensus by particles** (programmable matter). Particles that each show one of two input
  colours must all end contracted with the same decision. Three settings:
  - Binary consensus by silent oblivious particles that do not see their own colour: four
    colours are necessary and sufficient, and $\Theta(n)$ epochs (Di Luna, Navarra and Piselli,
    a preprint; the colour bound is argued informally).
  - Majority consensus with chirality, by particles that also see their own colour: 23 colours
    and $O(n^2 d)$ epochs (same paper).
  - Reconfigurable circuits: $O(1)$ synchronous rounds (Feldmann, Padalkin, Scheideler and
    Dolev).

### References

- **New further reading (read in full or, where marked, in part; all preprints).**
  - **Linear search.** Krizanc: with $b$ random bits the optimal ratio on the line is known
    exactly for every $b$; one bit gives $4 + 2\sqrt2$, and each further bit roughly halves the
    distance to the randomised optimum of about $4.5911$.
  - **Online exploration.** Fritsch: unicyclic graphs are explored at most twice the optimal
    cost, which matches the lower bound 2 from tadpole graphs.
- **New references for the rendezvous-search problem.** Anderson and Weber (1990), Weber (2012,
  three locations), Dani, Hayes, Moore and Russell (2016), Han, Du, Vera and Zuluaga (2008), and
  Cembrano, Fischer and Klimm (2026, finitely many locations). The 1990 and 2008 papers were not
  read; their results are cited as reported by later papers.
- **Published versions.**
  - Goswami, Bhattacharya, Das and Mandal, perpetual exploration of a ring with a Byzantine
    black hole: Information and Computation 314 (2027), after OPODIS 2024.
  - Moses, Redlich and Stock, broadcast by mobile agents in dynamic networks: Theoretical
    Computer Science (2026), after the SAND 2025 brief announcement.
  - Jawhar and Kranakis, capturing a moving target on star graphs, and Kumar, Molla, Pattanayak
    and Pramanick, grid dispersion: ICDCN 2027 (DOIs registered, dated 3 January 2027). The
    dispersion settings no longer mark the grid result as a preprint.
  - The journal and ICDCN texts were not seen; the versions read are the arXiv ones.

## 2026-12-09 — Black hole search by particles

### New problems

- **Black hole search by particles** (programmable matter). Particles in a convex area of the
  triangular lattice must find a node that destroys every particle that moves onto it (Di Luna,
  Navarra and Piselli, a preprint; two settings). Silent, oblivious particles with chirality
  and a light that only the others see cannot locate the black hole exactly with two
  particles, or with three particles and at most two colours. Three particles with two colours
  confine it to at most five nodes in $\Theta(N)$ rounds, $N$ being the number of nodes of the
  area, and neither two particles with two colours nor three particles with one colour can.

### References

- **New further reading (read in full).**
  - **Rendezvous.** Du (a preprint): in symmetric rendezvous on the complete graph $K_n$, the
    Anderson–Weber strategy is not asymptotically optimal; the least expected meeting day
    $M_n$ satisfies $0.8115 \le \liminf M_n/n \le \limsup M_n/n \le 0.8285$, and
    $3.5200 \le M_4 < 3.5622$ (computer-assisted bounds).
  - **Centralised transformations.** Kostitsyna, Liedtke and Scheideler (Theoretical Computer
    Science 1085, 2026): a distributed algorithm by which sliding squares with one leader form
    a rhombus in $O(n^2)$ synchronous rounds.
- **Published version.** Adamson, *Exploring Temporal Graphs with Frequent and Regular Edges*,
  is now cited by its journal version (Information Processing Letters, 2026; from Crossref,
  text not compared with the preprint read).

## 2026-12-06 — Simulators on the home page

### Site and book

- **Watch the algorithms run.** The home page lists the five simulators with the problems that embed
  them, and can start one case of each in the page. Problems with a simulator carry a ▶ in the model
  trees; a link from the home page opens the problem at its simulator. The book's reading guide and
  the plain landing page list the same simulators.
- **Loading screen.** While the data loads, the page shows a progress bar with the number of files
  fetched; pages that arrive already rendered show a thin bar at the top of the window.
- The atlas links [Moving and Computing (MAC)](https://sbrinz.di.unipi.it/MAC/MovingAndComputing/index.html), the meeting of its research community.

## 2026-12-03 — Constant-competitive online exploration, near-optimal rendezvous, gray holes

### New problems

- **Perpetual exploration with a gray hole** (exploration). Agents must visit the safe part of a
  graph forever although one node may destroy the agents on it, let them pass, or erase what is
  written there, so it may never be located (Goswami et al.; Bhattacharya et al.; a preprint by
  Bhattacharya, Chand, Mandal and Pattanayak; 15 settings on rings, trees and arbitrary graphs,
  with face-to-face meetings, pebbles or whiteboards, known or unknown $n$, and up to $f$
  Byzantine agents). The three papers moved here from the further reading of black hole search.

### New settings and results

- **Exploration with lights: infinite grids.** The network axis gains the infinite triangular and
  infinite hexagonal grids, and the goal axis an *eventual visit* goal (every node visited at
  least once). Six settings: four robots never explore either grid, whatever their colours and
  visibility; on the triangular grid five robots with three fixed colours and $\varphi = 1$
  suffice (a preprint by Babický and Opler, improving Das and Sau's five robots with four
  colours and $\varphi = 2$), and eight oblivious robots with $\varphi = 2$; on the hexagonal
  grid five robots with three colours and $\varphi = 2$, nine oblivious robots with
  $\varphi = 3$, and twelve robots with $\varphi = 1$, where an ambiguous rule is unavoidable.

- **Online graph exploration.** A preprint by Baligács, Coester and Zbysiński gives a
  deterministic constant-competitive algorithm for arbitrary weighted graphs, resolving the
  open question of Kalyanasundaram and Pruhs (1994). The algorithm pairs Blocking with
  scale-dependent clusters organised into cluster paths; the competitive ratio on general
  graphs is now constant on both sides (at least 4 against $O(1)$), with the exact constant
  open.
  The problem page now puts the 2026 results of Baligács and coauthors in perspective: how
  the bounds moved, what the new separation property adds to Blocking, the size of the
  constant the proof gives (at most 72 576, against 4 below and 16 on planar graphs), and
  which bounds are peer reviewed.
- **Rendezvous, gathering, treasure hunt and exploration.** A preprint by Pattanayak narrows
  the gap for deterministic synchronous rendezvous of two labelled agents in arbitrary
  anonymous graphs from $\Omega(n^2)$ vs $\tilde O(n^5\log\lambda)$ to
  $\Omega(n^4 + n^2\log\lambda/\log n)$ vs $O(n^4\log n + n^2\log\lambda)$ (using
  entry-port feedback and exhaustive search; within $O(\log n)$ for even $n$ and $n$
  divisible by 3). The same construction gives $\Omega(n^4)$ edge traversals for
  asynchronous rendezvous, $\Omega(n^4/k^4)$ rounds (and $O(n^4\log n + n^2\log\lambda)$
  without detection) for gathering $k$ labelled agents, and $\Omega(n^4)$ moves (against
  $O(N^4\log N)$ with unbounded memory) for single-agent exploration and treasure hunt. The
  ranked open problem on rendezvous is updated accordingly and keeps its rank.
- **Asynchronous collective tree exploration.** In arXiv v2 of Cosson and Massoulié
  (retitled *Asynchronous Collective Tree Exploration: Communication Meets Randomness*),
  the distributed whiteboard move bound improves from $2n + O(k^2 2^k D)$ to
  $2n + O(k 2^k D)$.

### Site and book

- In the ranked open problems (open-questions page, the ranking essay and the book), a
  citation of a preprint carries the *preprint* tag, and a question that a preprint has
  advanced states the original question and its peer-reviewed bounds first, then the
  preprint result in a paragraph of its own (collective tree exploration, rendezvous).

### References

- **New further reading (read in full).**
  - **Rendezvous.** Georgiou, Gravel, Kapusin and Mandic (ISAAC 2026): randomised symmetric
    rendezvous on the integer line by oblivious self-distance strategies ($R_d = \Theta(d^2)$
    for known $d$, exact $R_1 \approx 6.4671$, and $O(d^{2+\eta})$ for unknown $d$).
- **Published versions.** Nine references upgraded to their published journal or conference
  versions (from Crossref and DataCite; texts not compared against the preprints read):
  Takahashi et al. (Theoretical Computer Science 1091, 2027), Kaur et al. (volume 1091,
  2027), Bhattacharya, Italiano and Mandal (JGAA 29(2), 2025), Gupta et al. (Theoretical
  Computer Science 1082, 2026; SAND 2024 brief), Alsaedi, Gudmundsson and van Renssen
  (IJCGA 35, 2025), Bodlaender and van der Zanden (IPL 142, 2019), Arrighi et al. (IPEC
  2023), Badri et al. (SSS 2024), and Amir, Rabinovich and Bruckstein (WAFR 2024 / SPAR,
  2026). Checked arXiv v2 of Kim, Kong and Choi (results unchanged).

## 2026-11-24 — Open questions by category

### Site and book

- The list of all open questions is grouped by model, then by problem family, with the number
  of open questions in each. On the site a menu at the top jumps to each group; the book's
  open-questions appendix follows the same order.

## 2026-11-23 — Online exploration below the logarithm, defected views

### New problems

- **Uniform deployment by myopic robots with lights** (exploration). Robots on a ring that see
  only $\varphi$ hops and carry lights must spread evenly (Shibata, Kamei, Ooshita and
  Kakugawa, SIROCCO 2026; 3 settings). Without a common direction, or with explicit
  termination, it is impossible even in FSYNC; with a common direction, $\varphi \ge
  \lfloor n/k\rfloor$ is necessary and, with 20 colours under SSYNC, sufficient.
- **Dynamic structure maintenance** (programmable matter). Agents that carry tiles keep a line
  or a tree of tiles connected forever while any tile may fail (Nokhanji, Flocchini and
  Santoro; Wang, Flocchini, Nokhanji and Santoro, EECSS 2026; 4 settings). Both papers moved
  here from the further reading of hybrid shape formation.

### New settings and results

- **Online graph exploration.** Two preprints posted on the same day, by Baligács and by Klimm,
  give $O(\log n/\log\log n)$-competitive algorithms for general weighted graphs, improving
  on the $O(\log n)$ of the nearest-neighbour rule (1977). Both modify hierarchical
  depth-first search; neither cites the other. Klimm states the constant,
  $(2+o(1))\ln n/\ln\ln n$ when $n$ is known. The lower bound is still 4, and whether a
  constant ratio is possible stays open.
- **Linear search for a target that emerges.** A new axis: the target can be detected only
  from an unknown time on (Georgiou, Jones and Krupsky, a preprint; 3 settings). One robot
  needs ratio exactly 9, as in the classical problem; two robots between 4.38 and $3+\sqrt6$;
  three robots between 3.28 and 4.34.
- **Evacuation with segment visibility.** Two robots that detect an exit on the segment joining
  them evacuate the unit disk in $2\sqrt3+\pi/3 \approx 4.51$ (Kranakis, a preprint), less
  than the 4.83 that two wireless robots need. The setting is part of *Search with segment
  visibility*.
- **Mobility faults.** The plane model has a new kind of fault: a faulty robot stops moving
  but its light keeps working. Two robots then meet at the faulty robot's position with
  exactly 3 colours, and $n$ opaque robots gather there with 7 or 26 colours (Pramanick, Jana,
  Mandal and Sharma, a preprint; 2 settings in gathering). Two settings of mutual visibility
  moved to this kind of fault.
- **Defected views.** The plane model has a new axis, *view*: a robot may see only $K$ of the
  other robots (chosen by an adversary, or the $K$ nearest) or of the occupied points.
  Gathering has 5 settings for it, from Kim et al. (OPODIS 2022), Shukla, Peddinti and Bhagat
  (a preprint) and Aliberti, Kim and Katayama (CANDAR Workshops 2025): for example, four robots that each see their two nearest
  gather in FSYNC in at most 4 rounds but cannot gather under SSYNC.
- **Treasure hunt by a finite-state agent with pebbles.** Two new axes (memory of the agent,
  markers), a topology value for paths and one setting on the infinite path, from Dobrev,
  Královič, Královič, Pardubská and Rossmanith (SIROCCO 2026): 2 pebbles are necessary, and with $O(\log\log d)$ pebbles
  $\Theta(d\log d)$ steps are necessary and sufficient.
- **Byzantine gathering under a round-robin scheduler.** A new scheduler value, a special
  case of the sequential scheduler. Robots gather with up to $\lfloor\sqrt{n}/2\rfloor$
  Byzantine robots, and no algorithm tolerates $\lceil n/2\rceil$ (Frei, Sudo and Wada, a
  preprint; 1 setting).
- **Mutual visibility with mobility faults in ASYNC.** Robots with lights and no common
  coordinate system reach mutual visibility in $O(n)$ epochs with 35 colours, whatever the
  number of mobility faults, outside a few excluded initial configurations (Pramanick, Jana
  and Mandal, SIROCCO 2026; 1 setting). The paper states its theorem without proof.

### References

New further reading. Each paper was read in full and is listed under its problem; none is
placed in a setting, because each needs an assumption the atlas does not have yet.

- **Collaborative exploration.** Cosson, Huang, Mitzenmacher and Vakilian (a preprint): tree
  exploration when every new node comes with a predicted subtree size.
- **Decontamination.** Dereniowski and Yang (a preprint): the largest subgraph that too few
  searchers can clean.
- **Exploration with colours, gathering on graphs.** Kim, Kong and Choi (a preprint): robots
  on a grid whose cells are a cellular automaton.
- **Collaborative exploration.** Higashikawa, Miyazaki and Okayama (SIROCCO 2026): $k$
  searchers explore grid graphs with holes at competitive ratio
  $O(k/\log k+\min(c,k))$, where $c$ is the number of hole corners.
- **Exploration with lights.** Das and Sau (ICDCN 2025, read in its SSRN preprint): five
  robots with four colours explore the infinite triangular grid without chirality.

New versions.

- Two preprints are now cited by their journal versions in Theoretical Computer Science:
  Kaur, Saxena, Mandal and Mondal on black hole search, and Balev, Sanlaville and Toullalan
  on the shortest temporal exploration.
- Jawhar and Kranakis on capturing a moving target by two robots are now cited by their
  journal version (Journal of Combinatorial Mathematics and Combinatorial Computing).
- The correction (2026) to Kamei and Tixeuil's maximum independent set paper was read: it
  supplies an algorithm listing that was printed wrongly; no result changes.
- The entries of Pramanick et al. (retitled *Asynchronous Indulgent Gathering of Opaque
  Robots*), Wada, Masuzawa and Sudo, and Sudo et al. follow their second arXiv versions,
  which were read and compared with the first.

### Corrections

- **Rendezvous with a mobility fault.** The note on the preprint of Pramanick, Jana, Mandal
  and Sharma now gives the conditions of its two theorems: 3 colours suffice with rigid moves, and 2 colours fail when
  the two robots may have mirrored coordinate systems.
- **Exploration under $T$-interval connectivity.** The statement no longer says that the
  agent is told the degree of its node; the second version of Sudo et al. removed it, with the
  same bounds.

### Site and book

- An assumption may now be a special case of some values of its axis only: a path is a tree
  but not a grid, and a round-robin scheduler is sequential but not FSYNC. The settings that
  carry over to a page follow this order.
- *Search with segment visibility* and *Evacuation* are linked as related problems.

## 2026-11-11 — A new home page and a new address

The atlas now lives at https://debasishpattanayak.com/mobility-matters/; the old address
redirects there.

### Site and book

- **Home page.** The home page opens with a drawing of a problem as a graph of settings,
  the counts of the atlas and how close its bounds are. Each model has a row with its
  families and problems, and the six highest-ranked open questions are listed before the
  perspectives, which are numbered in reading order.
- **Address.** The citation, the BibTeX entry, the book and the metadata for search
  engines give the new address.
- **Simulator.** The pages of convergence, gathering, circle formation and uniform circle
  formation embed runs of the LCM Simulator: the centre-of-gravity rule, go-to-centre with
  limited visibility, gathering under a sequential scheduler, the smallest enclosing circle
  and uniform circle formation. The book links to the same runs.
- **Book.** Perspectives open with a drop cap and close with an ornament; each part has a
  drawing on its title page and a coloured tab on the outer edge of its pages; each problem
  carries the glyph of its model beside its section number; the title page shows a problem
  as a graph of settings.
- **Perspectives.** Each perspective now reads as one continuous essay, on the site and in
  the book: the headings inside it are gone. The ranked list of open problems keeps its
  numbered headings.
- **Citations in the book.** Neighbouring citations share one pair of parentheses, and every
  bibliography entry ends with the pages that cite it.

### New problems

- **Search with segment visibility.** Robots start at one point of the plane and find a target
  when it lies on the segment joining two of them (Kranakis, a preprint; 4 settings). With
  $k \ge 3$ robots the optimal competitive ratio is exactly $\sec(\pi/k)$, with or without
  knowing the distance; two robots that know the distance need exactly $1+\sqrt3+\pi/6$, and
  for two robots that do not, the ratio lies between about 3.29 and 8.93.

### New settings and results

- **Treasure hunt.** A preprint of Xin finds a treasure that may appear after the agent starts
  within $O(n^{\theta}\log n\,(\log\log n)^{1+\varepsilon})$ steps on graphs whose nodes all
  have the same degree, against $O(n^{\theta(1+1/a)})$ before. All three bounds of the setting
  now state that they are proved for such graphs.
- **Exploration of temporal graphs with a known schedule.** Bastide, Groenland, Michel,
  Rambaud and Smolarova (a preprint) bound exploration by $O(n^{3/2}\sqrt{\overline{\Delta}\log n})$
  in the average temporal maximum degree $\overline{\Delta}$: $O(n^{3/2}\sqrt{\log n})$ for
  bounded degree and for planar underlying graphs.

### Corrections

- **Temporal exploration.** Bounds quoted from Bastide et al. had the logarithm outside the
  square root; they read $\sqrt{\Delta\log n}$. The planar $\Omega(n\log n)$ example has
  maximum degree 3 and path snapshots, not maximum degree 4.

### References

- Saxena, Molla, Mondal and Sharma's exploration of dynamic graphs under a semi-synchronous
  scheduler is now cited by its DISC 2026 version, *Dynamic Graph Exploration: Semi-Synchrony
  and Dynamic Port Labeling*.
- Two preprints follow their new arXiv versions: Sudo et al. is now titled *Online Graph
  Exploration under T-Interval Connectivity*, and the rendezvous paper on variable
  disorientation lists Wada first.

## 2026-11-02 — Every version of every paper, eight new problems

References now list every version of a paper with its own links, eight problems are new,
and a search for papers that the bibliography lacked added settings and results across
the atlas.

### New problems

- **Online exploration of weighted graphs.** One agent with unbounded memory, measured
  against a shortest tour (7 settings). The competitive ratio is between 4 and
  $O(\log n)$ in general and constant on graphs that exclude a fixed minor. On weighted
  cycles the deterministic ratio is exactly $(1+\sqrt3)/2$ (Miyazaki, Morimoto and Okabe),
  and a randomized agent does better. Known graphs with weight estimates have settings of
  their own.
- **Gathering by oblivious robots on graphs.** Look–Compute–Move robots on rings,
  hypercubes, the infinite grid, finite grids, trees, complete graphs and graphs that are
  not vertex-transitive, with round robin as an activation order. On finite grids and
  trees no multiplicity detection is needed (D'Angelo, Di Stefano, Klasing and Navarra).
  On complete graphs under FSYNC with strong multiplicity detection the setting follows
  Cicerone, Di Stefano and Navarra, whose lower bound is proved only for a Fibonacci prime
  number of robots. A computer-assisted proof shows that four robots on a ring of seven
  nodes cannot gather asynchronously (D'Emidio, Di Stefano, Frigioni and Navarra).
- **Broadcast by agents in dynamic graphs.** How many agents spread a message when an
  adversary changes the graph every round (7 settings).
- **Search for a moving target.** One or two robots on the line or on $m$ rays, by what
  they know of the target's distance and speed (28 settings). The eight one-robot cases of
  Coleman, Kranakis, Krizanc and Morales-Ponce were read in full. A robot that knows the
  distance but not the speed of a target moving away has ratio $(1-u)^{-4+o(1)}$, and no
  strategy achieves $O((1-u)^{-4+\varepsilon})$ (Coleman, Ivanov, Kranakis, Krizanc and
  Morales-Ponce).
- **Collision-free exploration.** Agents that may never share a node: from labelled graphs
  with a map ($\Theta(n\Delta^*)$ rounds) to two identical agents in anonymous graphs,
  which need vision of radius 2 or coloured pebbles (10 settings).
- **Deciding graph properties by mobile agents.** Which properties of their start
  configuration agents in an anonymous graph can decide (7 settings). After Fraigniaud and
  Pelc (decision against verification with a certificate, and a complete problem for
  verification), Bampas and Ilcinkas (finer classes), and Izumi et al. (one bit of agent
  memory with constant-size whiteboards decides as much as $O(n)$ bits).
- **Delivery by energy-constrained agents.** Agents with budgets carry a message from a
  source to a target, handing it over (5 settings). Delivery is strongly NP-hard even on
  unweighted graphs with equal budgets (Chalopin, Das, Mihalák, Penna and Widmayer, who
  posed the problem) and on planar graphs, weakly NP-hard on a path, and linear on a path
  with equal budgets; a budget factor of 3 is tight unless P = NP. Returning delivery, a
  fixed path and energy exchange are described in the notes.
- **Uniform deployment on graphs.** Agents on distinct nodes must end evenly spread
  (3 settings). On a dynamic ring one agent can be blocked forever, so all but one spread,
  with an optimal number of moves (Shibata, Sudo, Nakamura and Kim).

Each new problem has *A first look* for newcomers and an animated figure that follows a
paper's algorithm or argument step by step.

### New settings and results

- **Exploration.** Single-agent exploration of T-interval-connected graphs with node
  identifiers. Temporal exploration with a known schedule gains new bounds, among them
  $O(\sigma n\log^3 n)$ steps for always-connected temporal graphs, where $\sigma$ is the
  number of 2-dimensional Weisfeiler–Leman colour classes (Kammer, Kiefer and Meintrup; a
  preprint). Exploration of dynamic graphs gains graphs that stay connected at every step:
  $2m-n+1$ silent agents suffice and $m-n+1$ are needed (Dobrev, Královič and Pardubská).
  In directed graphs the notes now cite Bender and Slonim (two cooperating agents learn
  any unlabelled digraph in expected polynomial time), Kutten (who introduced the
  deficiency of a digraph) and Foerster and Wattenhofer (visiting every node rather than
  every arc).
- **Collaborative exploration.** An axis for a team that must occupy a connected set of
  nodes in every round, with a setting for Mutzari, Aumann and Kraus.
- **Exploration by oblivious robots.** With Devismes's protocol for rings of five to eight
  nodes, four probabilistic robots explore every ring of more than four nodes and stop.
- **Black hole search.** Dynamic graphs with whiteboards. An axis for a black hole that may
  appear at any time, even at the home base: three synchronous agents are necessary and
  sufficient on an oriented ring, asynchronous agents cannot announce the location once
  and for all (Bonnet, Bramas and Lamani), and four agents suffice on arbitrary graphs
  (Kaur, Saxena, Mandal and Mondal).
- **Decontamination.** Monotone decontamination of dynamic graphs.
- **Rendezvous.** Paths with labelled nodes, with the lower bound of Miller and Pelc. Two
  settings for labelled agents in infinite trees (Bhagat and Pelc): exponential in the
  distance with arbitrary delay, $O(d\log L)$ in oriented trees with simultaneous start.
- **Treasure hunt.** Dynamic graphs.
- **Gathering.** On graphs, new bounds for weakly Byzantine agents. In the plane:
  self-stabilizing gathering with two colours; FSYNC gathering without multiplicity
  detection; an axis for restricted initial configurations, with crash-tolerant gathering
  in ASYNC from a restricted start; and robots that agree on one axis and tolerate any
  number of crashes, even when they block each other's view (Bhagat, Gan Chaudhuri and
  Mukhopadhyaya).
- **Scattering.** Asynchronous scattering with weak multiplicity detection, and with blind
  robots and rigid moves (a preprint of Léchine and Tixeuil).
- **Mutual visibility.** Mobility faults under a movement budget; one bit of internal
  memory.
- **Pattern formation.** With chirality, the atlas cites the characterisation of Cicerone,
  Di Stefano and Navarra (its journal paper), which replaces the disputed algorithm of
  Fujinaga et al.
- **Patrolling.** Fence patrolling by robots with distinct speeds is settled on the segment
  (almost twice the length of partition) and on the one-way circle (unboundedly more than
  the cyclic strategy) by Haeupler, Kuhn, Martinsson, Petrova and Pfister.
- **Search.** Randomized search on $m$ rays.
- **Programmable matter.** A communication axis (local, or reconfigurable circuits) and a
  synchronous scheduler: with circuits, stationary particles elect a leader in $O(\log n)$
  rounds with high probability (Feldmann, Padalkin, Scheideler and Dolev; Warner and
  Scheideler). Stationary randomized leader election, and new bounds for shape formation
  by an agent with tiles.
- **Models and perspectives.** The sequential schedulers of Feletti, Flocchini, Prencipe and
  Santoro join the landscape of robot models. The perspective on weak robots gains the
  scheduler hierarchy on graphs, a certified link between continuous and discrete moves,
  and fault detection.

### Corrections

- **Rendezvous.** Anonymous agents that start with a delay can meet even from symmetric
  nodes once the delay reaches a threshold (Pelc and Yadav); this corrects the note of that
  setting.
- **Separation.** The figure caption credited the asynchronous algorithm (separation into
  parallel lines) to Seike and Yamauchi, who solved the synchronous case; it is due to
  Flocchini et al.
- **Exploration of directed graphs with one pebble.** Checked against the full text of
  Fraigniaud and Ilcinkas: the memory lower bound is proved for perpetual exploration and
  holds even with up to $n$ pebbles, and the one-pebble algorithm needs no knowledge of $n$
  but takes exponential time; polynomial time is reached with $O(\log\log n)$ pebbles.
- **Robots in the plane.** A quotation that the model attributed to Défago et al.
  (Distributed Computing 2020) comes from Clément et al. only.
- **Gathering on rings.** Model checking found deadlocks in a published ring-gathering
  algorithm (Doan, Bonnet and Ogata; in further reading).

### References

- **Which version is cited.** A paper is cited by its journal version; without one, by its
  full conference version; with only a brief announcement or short paper, by that. Every
  reference was looked up in Crossref, DataCite, arXiv and HAL: 29 now cite another version
  (25 a journal version), 177 list their other versions (156 of them with a DOI), and 11
  gained their arXiv preprint. Coleman et al. (JCSS 2026), Bampas et al. (Algorithmica 2017)
  and two papers of Cicerone et al. are also cited by their journal versions. Kim, Katayama
  and Wada's journal version states a weaker time bound than their preprint, so the two have
  separate entries.
- **Links.** Each version has its own links, including a direct link to an open PDF
  (LIPIcs, HAL, open-access journals, arXiv) where one exists: 92 PDF links besides the
  arXiv ones.
- **Preprints.** Results and lower bounds from the 18 papers that exist only as preprints
  are marked *preprint* on the site and in the book.
- **Dates.** The timeline dates a paper by its first appearance in any form; for 86 papers
  an earlier arXiv preprint or conference version moves it earlier. Four conference papers
  now carry the year of the meeting, not of the proceedings.
- **Version read.** Where the version checked is not the cited one, the reference says
  which it was (158 references, mostly arXiv versions).
- **Repeated versions.** Two references listed one version twice (the PODC 2002 paper of
  Dobrev, Flocchini, Prencipe and Santoro, which ACM registered under two DOIs, and the
  Intelligent Computing 2023 paper of Das et al.); the two SSRN postings of Adamson et al.
  now carry their months.
- **A search for missing papers.** The works of the watched authors and the topics of every
  problem were searched; 564 papers were missing from the bibliography. Those that could be
  obtained were read and placed: the new settings and results above, and more than 250
  papers in further reading. Among them: two agents meet in an always-connected temporal
  graph with a known schedule in $O(n\log^3 n)$ steps (Kammer, Kiefer and Meintrup); black
  hole search with verification in dynamic graphs (Kaur and Saxena); safe exploration of
  temporally connected graphs with any number of black holes (Feletti, Flocchini, Prencipe
  and Santoro); multi-agent rotor-routers; treasure hunt in the plane and with quantum
  pebbles; black hole search in dynamic tori and cactus graphs; map construction by a
  painting agent; energy-constrained exploration; and near-gathering.
- **Directed graphs.** Seven papers on directed graphs joined the bibliography. Further
  reading gains black hole search in directed graphs, where some instances need a number of
  agents exponential in the in-degree of the black hole and synchrony changes how many are
  needed (Czyzowicz, Dobrev, Královič, Miklík and Pardubská; Kosowski, Navarra and
  Pinotti); learning a finite automaton without a reset by homing sequences (Rivest and
  Schapire); and log-space universal traversal sequences for regular digraphs with
  consistent labels (Reingold, Trevisan and Vadhan).

### Site and book

- This changelog is a page of the site.
- The references page filters by model, role in the atlas (posed the problem, introductory
  result, current best, lower bound, further reading, and others) and kind of publication;
  each entry says which models and problems cite it, in what role and in which settings.
  Every model page ends with its papers, listed by problem.
- Papers that share an author–year label are told apart by a letter (2020a, 2020b) on the
  site, as in the book.
- The book opens with an abstract page; the abstract describes the settings as a directed
  acyclic graph.
- In the repository, each problem file is in the folder of its family
  (`data/problems/<family>/<id>.json`).

## 2026-10-22 — Full texts checked, 26 new settings

100 papers that had been cited from abstracts or later surveys were read in full. About
70 "as reported" and "abstract only" remarks now cite the theorem directly, and 11 draft
settings are verified.

### Corrections

- One crash among three wireless robots in a disk needs at least
  $1+4\pi/3 \approx 5.188$, not $5.082$.
- The two-robot impossibility for grid exploration is proved only for visibility 1.
- With one common axis, robots in the plane only reach a segment of length 1; gathering at
  a point needs a compass.
- The rooted MIS algorithm by agents needs no knowledge of $n$ or $\Delta$.
- Three plane-robot settings now record the rigid moves their papers assume.

### New settings and results

- 26 new settings, among them priority and weighted evacuation on the line, disk
  evacuation and search with crash and Byzantine robots, triangles and squares with many
  wireless robots, terminating ring exploration with visibility 2, triangular grids,
  rotor-router with chosen pointers, one-way and two-way circle patrolling, event-driven
  scattering, MST from an arbitrary start, mutual visibility with crash faults and one
  axis, randomized pattern formation, and time-optimal gathering with a compass.
- Also: weighted evacuation on the disk; MIS from a rooted start without knowledge of $n$
  or $\Delta$; rotor-router lock-in in $O(m)$ when the designer knows the ports; and the
  counterexample of Dumitrescu, Ghosh and Tóth to the cyclic patrolling conjecture.

### Site and book

- The scattering figure follows the published rule.

## 2026-10-17 — Ring exploration, oriented grids and two-robot models

- **Exploration by oblivious robots.** Ring results corrected and completed: separate lower
  bounds with their scope (4 robots, 5 for even $n$, impossible when $k \mid n$,
  $\Omega(\log n)$); new axes for the scheduler, randomness and goal; and new settings for
  SSYNC rings, probabilistic SSYNC rings and exclusive perpetual ring exploration.
- **Dispersion.** An axis for the orientation of a grid. Oriented grids reach $O(\sqrt k)$
  time with $O(\log k)$ memory (a preprint), and the crash and Byzantine grid settings are
  placed by orientation. The case tree now splits by topology and orientation before
  faults.
- **Robots in the plane.** The landscape of two-robot models is complete: 29 new
  relations, three new separating tasks, and incomparability now carries over to
  equivalent models.
- **References.** 20 new references.

## 2026-10-14 — Redesign, glossaries and a reorganised book

- **Reading.** Problem pages read as chapters: a contents rail, then the statement,
  *A first look*, *What is known* (one row per setting with its best bounds and how tight
  they are), all open questions grouped by setting, history, relations, perspectives and
  the case tree.
- **Design.** Serif text in a 75-character column, fewer boxes, quieter colours, and a
  light/dark switch. Figures are larger, with stronger lines, frame labels above the
  drawing and a play/pause button; they respect "reduce motion". Pages stay readable if a
  CDN library fails to load.
- **Words.** Every problem has a glossary; its summary, statement, primer and figure use
  those words and define each at first use. Map construction, near-gathering and pattern
  sequences received corrections found on the way.
- **Notation.** In partitioning, $k$ is the number of groups (each of $n/k$ robots); in
  chauffeuring the number of exits is $e$.
- **Findable.** Every problem, setting, model and perspective has its own address (for
  example `problem/dispersion/base/`) with the page already in the HTML, so search engines
  and language models can read and cite it. A full sitemap, `llms.txt` and
  `llms-full.txt` (the whole atlas as text). The home page shows when the atlas was last
  updated, and the single-file offline build works without a connection.
- **Book.** Figures redrawn as TikZ figures in a paper's style. Each problem has a drawn
  case tree, a *What is known* table and lighter setting sections. Citations no longer
  produce double parentheses.

## 2026-10-12 — First public version

- 51 problems in four models (mobile agents on graphs, mobile robots in the plane, search
  in geometric domains, programmable matter), each with an assumption tree, bounds,
  sources and open questions.
- Every assumption axis with its origin and formal definition; per-model notation and an
  index of assumptions.
- *A first look* (a plain-language primer) for every problem; ten perspectives.
- Explore by assumptions; search; a notation page; acknowledgements.
- The book `mobility-matters.pdf`, generated from the same data.
- Contributions through GitHub issues; a weekly search for new papers.
