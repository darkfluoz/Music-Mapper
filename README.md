# Music-Mapper
Using the Mapper algorithm, be able to find interesting structures that songs generate (in MIDI) depending on their relation between entropy, time and harmony.

Mapper1 shows the relation between the entropy and time with the harmony, Mapper2 shows the relation between entropy and harmony and Mapper3 shows the relation between time and harmony.

More specifically, we have defined X as our topological space of "musical notes" which are vectors in R^12 where each component will specifically tell how much time each tone sounds in a 
specific time window (every tone is class modulo 12 taking into account each unique note, not taking into account pitch). This is based from MIDI files from any song you may choose. Our filter 
function will be (time,entropy), (entropy) and (time) respectively to the Mapper number and the clustering algorithm will always be DBSCAN which will analyze harmonical proximity between different
time windows. In Mapper2, due to the usual simplicity and the relevancy you may find on the weight of an edge between two nodes other than its main structure, you have the options to color the graph
depending on time progression or entropy progression and see a simpler version which will show the weight of each edge, which'll reveal how strong some structures may be within a song.

Furthermore, this shows an interpretable graph due to all subsets of R^n being paracompact (see Nerve Theorem) which will make the final graph homotopically equivalent to whatever structure
the song may have taking into account certain filter functions and our cluster algorithm. The notes' harmonies have been adapted to be able to fit in K-Simplexes.

Now for an example analysis of a graph to familiarize with the usage of this:
