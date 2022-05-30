# Power Atlas Notes

- Paper: [Functional Network Organization of the Human Brain](https://doi.org/10.1016/j.neuron.2011.09.006)
- Chord diagram: [ObservableHQ](https://observablehq.com/@brian-pho/brain-power-atlas-chord-diagram)

## Nodes and Connections

- The atlas contains 264 nodes categorized into 14 ROIs/systems. The number of nodes per system is given below.
- The number of total connections is each node connected to all nodes, so 264 * 264 = 69696 connections. This is also the connectivity matrix.
- However, the number of unique connections is less because 69696 contains duplicates, specifically recurrent connections (a node connected to itself, which is always a correlation of 1) and mirrored connections (the connectivity matrix doesn't distinguish between node a -> node b or node b -> node a; the connections are undirected).
- The calculation for number of unique connections can be done in two ways
  - (264 * 264) / 2 - (264 / 2) = 34716
  - (264 * 263) / 2 = 34716
- The Power atlas in Nilearn is in MNI space

## Modifications

- For my project, I've modified the atlas in a few ways
  - Extrapolated uncertain (white) ROI nodes using the label of the closest ROI
    - E.g. ROI 1 is categorized as "Uncertain" but using the closest node, it's instead categorized as "Visual".
  - Changed colors to be more visible and to match the Matplotlib color pallet
    - E.g. Pale blue -> lightsteelblue, Black -> navy, Teal -> lime

## Legends

- The original atlas labels were found here: <https://www.jonathanpower.net/2011-neuron-bigbrain.html>

### Original 

| Color     	| System                         	| Number of Nodes 	|
|-----------	|--------------------------------	|-----------------	|
| White     	| Uncertain                      	| 28              	|
| Cyan      	| Sensory/somatomotor hand       	| 30              	|
| Orange    	| Sensory/somatomotor mouth      	| 5               	|
| Purple    	| Cingulo-opercular Task Control 	| 14              	|
| Pink      	| Auditory                       	| 13              	|
| Red       	| Default mode                   	| 58              	|
| Gray      	| Memory retrieval?              	| 5               	|
| Teal      	| Ventral attention              	| 9               	|
| Blue      	| Visual                         	| 31              	|
| Yellow    	| Fronto-parietal task control   	| 25              	|
| Black     	| Salience                       	| 18              	|
| Brown     	| Subcortical                    	| 13              	|
| Pale blue 	| Cerebellar                     	| 4               	|
| Green     	| Dorsal attention               	| 11              	|

### Modified

| Color          	| System                         	| Number of Nodes 	|
|----------------	|--------------------------------	|-----------------	|
| Cyan           	| Sensory/somatomotor hand       	| 30              	|
| Orange         	| Sensory/somatomotor mouth      	| 5               	|
| Purple         	| Cingulo-opercular Task Control 	| 14              	|
| Pink           	| Auditory                       	| 13              	|
| Red            	| Default mode                   	| 74              	|
| Gray           	| Memory retrieval               	| 5               	|
| Lime           	| Ventral attention              	| 9               	|
| Blue           	| Visual                         	| 36              	|
| Yellow         	| Fronto-parietal task control   	| 28              	|
| Navy           	| Salience                       	| 20              	|
| Brown          	| Subcortical                    	| 13              	|
| Lightsteelblue 	| Cerebellar                     	| 6               	|
| Green          	| Dorsal attention               	| 11              	|