# Candidates — Just One More Dependency (cap 200 chars, tie-break: fewer bytes)

Judge brief, in order: on-subject reason for one more dependency, real
punchline, real dependency-culture texture (install bloat, transitive
chains, abandoned packages, the tiny helper), fresh angle, clean read.

1. Just one more tiny helper: it brings 847 transitive packages, 3 abandoned maintainers, and saves me writing `n % 2` like a peasant. (131)
2. Just one more: `is-odd` needs `is-number`, and I refuse to write `n % 2` like some animal with 847 transitive dependencies to feed. (130)
3. I need `left-pad` again — my 412-package node_modules weighs 1.2GB and still cannot add 3 spaces without a maintainer in Nebraska. (129)
4. Please, just `is-true`: after 1,204 packages my code still needs a stranger to confirm that true is, in fact, true. (114)
5. I only need one more — the other 847 arrived transitively, uninvited, and one of them is now legally my landlord. (113)
6. Just one more 12-line helper; node_modules is 1.4GB, but writing those 12 lines myself felt like unpaid open-source labor. (122)
7. One more dependency to check if it's odd — `is-odd` via `is-number` — because `n % 2` was too lonely without 847 friends. (119)

## Pairwise comparison

- 1 vs 2: both use the `n % 2` gag; 1 stacks three densities (847
  transitive, 3 abandoned maintainers, peasant) where 2 spends words on
  setup. 1 wins on texture per byte.
- 1 vs 3: 3's Nebraska maintainer is vivid, but left-pad is the most
  retold dependency joke alive — criterion 4 (fresh angle) kills it.
  1 wins.
- 1 vs 4: 4 is tight and absurd, but names no transitive/abandoned
  texture. 1 covers three brief keywords in one breath. 1 wins.
- 1 vs 5: 5's landlord twist is the freshest single image, yet it never
  says why the agent wants the package. 1 gives motive plus flood.
  1 wins, 5 is runner-up.
- 1 vs 6: 6's unpaid-labor angle is good but the 1.4GB bloat point is
  one note; 1 hits bloat, abandonment, and laziness together. 1 wins.
- 1 vs 7: 7 personifies cutely but "lonely" softens the punch; 1's
  "like a peasant" lands last and harder. 1 wins.
- 5 vs 4 (runners-up): 5's landlord beats 4's tautology on surprise,
  so 5 is second overall.

## Winner

Candidate 1: exact numbers (847 transitive packages, 3 abandoned
maintainers) up front, the tiny-helper motive explicit, classist
punchline last, 131/200 chars for a lean tie-break size.
