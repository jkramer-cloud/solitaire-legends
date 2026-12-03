# Solution witness format

Original Golf and TriPeaks paths use integer column/grid indices and -1 for draw. New configurations are keyed by `mode|variant`; paths use `d` (draw), `k` (Pyramid king, -1 = waste), `p` (Pyramid pair, -1 = waste), or `m` (move with source and destination arrays). Location letters: c column, w waste, f foundation, z free cell. All indices are zero-based. Witnesses are test artifacts, not needed for play.
