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

# ideas:
* in topic structure 
* BrowsePath as Property in [MetaDataField](https://reference.opcfoundation.org/Core/Part14/v105/docs/6.2.3.2)
* Properties of [DataSetWriterProperties](https://reference.opcfoundation.org/Core/Part14/v105/docs/6.2.4.4)
* Defining additional Fields in Dataset

# Recommendation Topic Struturce
## Overview
- Hierarchie 
## advantages
todo

## disadvantages
- fit not good in opc ua standard

# Recommendation Property of MetaDataField
## Overview
todo
## advantages
todo

## disadvantages
todo

# Recommendation Property of DataSetWriterProperties
## Overview
todo
## advantages
todo

## disadvantages
todo

# Recommendation Additional fields in Dataset
## Overview
todo
## advantages
todo

## disadvantages
todo




