Using the Mapper algorithm (with kmapper library), be able to find interesting structures that songs generate (in MIDI) depending on their relation between entropy, time and harmony.

Mapper1 shows the relation between the entropy and time with the harmony, Mapper2 shows the relation between entropy and harmony and Mapper3 shows the relation between time and harmony.

More specifically, we have defined X as our topological space of "musical notes" which are vectors in R^12 where each component will specifically tell how much time each tone sounds in a 
specific time window (every tone is class modulo 12 taking into account each unique note, not taking into account pitch). This is based from MIDI files from any song you may choose. Our filter 
function will be (time,entropy), (entropy) and (time) respectively to the Mapper number and the clustering algorithm will always be DBSCAN which will analyze harmonical proximity between different
time windows. In Mapper2, due to the usual simplicity and the relevancy you may find on the weight of an edge between two nodes other than its main structure, you have the options to color the graph
depending on time progression or entropy progression and see a simpler version which will show the weight of each edge, which'll reveal how strong some structures may be within a song.

Furthermore, this shows an interpretable graph due to all subsets of R^n being paracompact (see Nerve Theorem) which will make the final graph homotopically equivalent to whatever structure
the song may have taking into account certain filter functions and our cluster algorithm. The notes' harmonies have been adapted to be able to fit in K-Simplexes.

The details for each version, take into account the parameters used are just an example and can be varied to user's purposes:
(We will be using "Everything in Its Right Place" by Radiohead as an example, MIDI file found in MIDIfind.com, in https://midifind.com/files/r/radiohead/radiohead_everything_in_its_right_place/1559-1-0-49557)
Note: In general, we're using a "minimum number of windows to form a node" to reduce the effect of "noise" (very small intervals of time where something very different happens will not appear in the graph) this can be modified if certain "spikes" are being searched.

Time only: Mainly used to observe harmony progression over time and continuity, colored over time, if colored by harmony you can group and see similar harmonical structures over different periods of time. 
Connections here will mean that there's a smooth tone variation over time (pitch could change abruptly or there could be many more instruments and the graph wouldn't notice), for that reason 
disconnections would mean that over a short period of time (window change) there's a significant enough variation in tone. You can accentuate or deafen the importance of this variation with the eps parameter 
on DBSCAN.Diverging paths that later converge, simplistically mean there's a certain harmonical continuity (both are connected to a first node) but are enoughly harmonically different, so it means that in a short period of time we have either a "soft" intermittence or just a change, depending on the nodes grouped it can be seen, and the later convergence means the intermittence stabilizes. If you search for these sort of intermittences you can try lowering the eps value but beware of having the first node connection.
This last property can be shown by our example:
<img width="766" height="654" alt="Captura (2)" src="https://github.com/user-attachments/assets/83ad685c-b01d-46e6-80d5-27bfb68b01e5" />
<img width="603" height="438" alt="Captura (4)" src="https://github.com/user-attachments/assets/63ec4a04-cf53-4174-8d3c-7ec1927e1156" />

In these cases we used different window lengths, because of that, the "intermittence intervals" represented by the diverging paths and then converging are actually grouped all together
which generates a continuity (and misses kind of a part of the general song structure). 

Entropy only: The difference between time and entropy coloration is that you see the entropic evolution over time (which means, the "chaos" structures you get over time, and you will also be able to detect when a song has very similar entropic values on very different time sections) versus the general idea of the entropy levels the song has. Here nodes will be connected purely off their harmonic and entropic similarity, which means it doesn't represent any sort of continuity but rather you can observe the different predominances of certain entropic levels or harmonic levels depending on their entropy (for example, it can show relations between a certain harmonic value and a high or low entropy). More complex structures, like, once again, diverging paths mean that on a similar or same entropic level we have different harmonic representations in the song (which is a normal phenomena, but the lack of these diverging paths may mean that certain tones only appear once again for certain entropy levels). There's also the option to observe a graph with weighted edges to be able to perceive the strength of the structures we get over the graph, as to be able to decide when we will consider certain structures also "noise" even tho it wasn't previously defined. Here big structures just mean that most of the song moves on progressively similar entropic levels, albeit doesn't represent any linearity due to the filter function only depending on entropy.
<img width="587" height="664" alt="Captura (6)" src="https://github.com/user-attachments/assets/1af20722-ff25-4ec2-94f5-0934ac904aef" />
Colored by Entropy.
<img width="736" height="714" alt="Captura (7)" src="https://github.com/user-attachments/assets/c132c1f5-691b-405f-8ded-4fe1409351ca" />
Colored by Time.

Time and Entropy: Here coloring by time or entropy will mostly show the same due to the connections being by time and entropy, can still be interesting to differentiate what are the main entropic values the song will take and what is the "order" of the structures. You will use this graph to see most of the intuitive representation of a song, as nodes will be connected by time, entropy and harmonic similarity which is just the usual perceived song progression.Here we will generaly observe much more complex structures (high tendency for windows of time to appear in 3 or more nodes, below 0.5 overlap we will get at most 4 coinciding nodes, it is recommended to use an overlap below that number, and also because most songs have some sort of linearity, a good example of having very sparce structures, which demonstrates high variability is "21st Century Schizoid Man"). Here the structures are also much more nuanced, a 4 node complete subgraph will represent a very close proximity between all the nodes (if you represent the two-dimensional filter grid you can easily see that all the connecting windows of time will need to fall into an inner intersection cross between the different overlap areas). Weaker structures (like triangles) will simply restrict less the connecting points which gives a lesser amount of assured connection between song parts. Once again, the continuity and repetition of these kind of structures will signify the sections of a song more definitively, now in time intervals, with the possibility of small subsections visible via different colorations, which also let you see song progression. Furthermore, all complex structures are at most built by the 4 node complete subgraphs (everything more complex can be subdivided into these grids, triangles, or simple edges).
<img width="949" height="745" alt="Captura (1)" src="https://github.com/user-attachments/assets/cdfd81aa-2762-4f5d-8ba2-1bd37e6ce806" />

Note: All of this is a very simplistic analysis of the graph, it is up to the user to by using the building blocks to be able to understand the different structures a certain song may produce, and use the parameters and colorations correctly.


