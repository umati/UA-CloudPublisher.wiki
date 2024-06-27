This document define a recommendation a way to transfer a OPC UA address space into OPC UA Pub/Sub

# Problem Description

Most OPC UA applications use a Server/Client model rather than Publisher/Subscriber (Pub/Sub). Furthermore, almost all Companion Specifications define an Address Space and no DataSetClasses or DataSets. For the umati Dashboard, the semantics of the address space are essential. Therefore, a mapping between OPC UA Address Space and OPC UA Pub/Sub must be defined for use with umati.

# Requirements to the Mapping 
(see https://github.com/umati/UA-CloudPublisher/issues/5#issuecomment-2060608587)
* Be able to react to dynamic changes in the address space (nodes are added / nodes are deleted)
* Resolve pro-mans references (NodeId as values)
* Hierarchy references must be mapped
* No-hierachy references should be mapped if necessary
* Provide TypeInformation
* Methods should already be considered
* Online detection (possibly as separate topics)
* Objects that can be empty.
* Events / alarms must be able to be mapped
* Coordinate the completeness of the run
* The encoding should be UA JSON
* Dimensioning for approx. 350 subscribers (machines + dashboard users)
* Custom DataType must be included
* The Address space include at least OPC UA machinery and maybe other  Companion Specifications based on it.

# Desing Decision
* The concept of OPC UA Part 14 should be followed as far as possible.