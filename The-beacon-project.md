A beacon is a service that responds with a simple ‘Yes’ or ‘No’ answer to a query which asks if a particular allele exists at a particular location with a repository or dataset. For example EGA has a beacon, and this can be queried. EGA also allows individual datasets to be queried. A Beacon network will pass the query to every beacon within the network, and return a result. For example, the EGA beacon could be developed as a set of n beacons, each of which queries one of the n datasets within EGA. The response of the current EGA beacon should be identical to the response of this hypothetical beacon network.

It has been determined that given an individual’s genome, it is possible to infer if the individual genetic data exists within a repository with some level of probability. The technique involves querying multiple locations of the individual’s genome. Once the number of responses reaches a certain threshold, one can infer that the individual does exist within the dataset with a probability p. The number of queries required is related to the size of the dataset, and the order in which the queries are placed. For example, querying rare variants first is more informative that common variants first. 

The deliverable here is a technique, or set of techniques, that can prevent re-identification within  a certain probability, within a Beacon network. Also DNS attacks must also be prevented. Consequences of these mitigation techniques must be minimised for non-malicious users. It is most likely easier to perform use case analysis on a single beacon for the listed users, then extend this to a network.
Complications that arise are the fact that we do not know what type of registry will be involved, and the services this registry will support. The registry could just be a list of beacons, or it could also maintain metadata about the beacon itself, and even about the data the beacon holds.


Users
Malicious user 1 (M1) who aims to prevent Beacon from operating
Malicious user 2 (M2) who aims to re-identify individuals whose data may or may not be within the Beacon Network
Anonymous Researcher without an ELIXIR ID
Registered user with an ELIXIR ID
Controlled Access user with full access to some Beacon datasets
The registry
Another Beacon

Case Type 1: Attacks on an individual Beacon
T1C1 - M1 tries to prevent a beacon working: This is similar to DNS attacks (and similar attacks) that can be launched against websites and services.
T1C2 - M2 tries to re-identify individual A. This is the 



Case Type 2: Attacks on the network
M1 tries to prevent a beacon network from working: This is an extension to T1C1. Assuming there are no other players, ensuring each and every Beacon is secure (T1C1) would also mitigate this scenario. If a registry does exists, we would need to ensure that the registry function is maintained under attack. Again similar techniques as those used against DNS attacks could be used.