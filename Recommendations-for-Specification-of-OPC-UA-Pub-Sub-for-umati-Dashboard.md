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
* The entry point of the mapping are the machine object in the MAchines folder of Machinery

# Desing Decision
* The concept of OPC UA Part 14 should be followed as far as possible.

# Mapping 

## Mapping of Objects and Variables
* A object is mapped to a DataSet 
* A variable is mapped as field to the DataSet.
If the variable contains childs (other Variables) a DataSet with the Childs is created.

### Example

![image](https://github.com/umati/UA-CloudPublisher/assets/12342602/91eae1d7-9d6f-4246-abb2-0ec5ea9b59bc)
The image shows a part of a address space
Each object is mapped to a DataSet:
- Production 
- ActiveProgram
- State
The Properties Name NumberInList, Id, Number are fields of the DataSets. The value of the CurrentState is mapped as field of the ActiveProgram and has a DataSet with his properties
- Production
- ActiveProgram
  - Name
  - NumberInList
  - CurrentState
- State
- CurrentState
  - Id
  - Number

### Explanation

A field can also contain properties but no other variables but the address space can contain more hierarchies. Properties of object also can not mapped to the properties of a field. A uniform mapping is therefore used for objects and variables so that access is always the same.

## Mapping of Reference

The Name of a DataSet is created by the BrowesPath of the object. The NamespaceUri is used instead of the NamespaceIndex so the Path is server independent.
It is possible that other BrowesPath are also possible. Alternative BrowsePath can be mapped to the description (see description feed of the MetaData)
Also references can be mapped into the description.

## Topic Structure

The generic Topic structure for OPC UA is
`<Prefix>/<Encoding>/<MqttMessageType>/<PublisherId>/[<WriterGroup>[/<DataSetWriter>]]`

For the umati Dashboard this Topic structure is restricted as followed:
- `<Prefix> = umati.v3`
- `<Encoding> = json`
- `<MqttMessageType> as in OPC UA PUB/SUB `
- `<PublisherId> = Name of the Client`
- `<WriterGroup> = Expanded NodeId of the object that represents the machine`
- `<DataSetWriter> = BrowsePath`

The BrowsePath in the DataSetWriter is build with a "." between each BrowseNames. The BrowseNames use only the namespaceindex to avoid collisions. For identification of the object the Name of the DataSet with expanded nodeid must be used.

**Examples**
```umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/2:Identification
umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production.3:ActiveProgram
umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production.3:ActiveProgram.1:State
```

```
umati.v3/json/metadata/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/2:Identification
umati.v3/json/metadata/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production.3:ActiveProgram
umati.v3/json/metadata/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production.3:ActiveProgram.1:State
```

**alternativ**

To be discussed: Instead of build a large TopicName with "." from the BrowsePath. The Path can also be split into different topic level like here:
```
umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/2:Identification
umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production/3:ActiveProgram
umati.v3/json/data/example_publisher_1/nsu=http:_2F_2Fexample.com_2FShowcaseMachineTool_2F;i=66382/3:Production/3:ActiveProgram/1:State
```
This solution is maybe better to debug but do not fit with the OPC UA PubSub sepc

## DateSetMeta 
The field of the DataSetMeta should mapped as flowed:
* Namespaces = as definied in Part 14
* StructureDataTypes = as definied in Part 14
* Name = BrowsePath with NamespaceUri instead of namespaceindex 
* Description = JSON-Object containing additional semantics (e.g, references)
* Fields = Contains the Field description of the variables/properties
  * Name = ExpanedBrowseName (NameSpaceUri#Name)
  * Properties = Not Used
  * other properties as definied in Part 14
* DataSetClassId = as definied in Part 14
* ConfigurationVersion = as defined in Part 14

**Description-JSON**
The Description field need to contain the following entries. The JSON object can extended vendor-specific if nessasary.

| Name                 | DataType       | Dimension | ModellingRule | Description                                                     |
|----------------------|----------------|-----------|---------------|-----------------------------------------------------------------|
| Type                 | Browsename     | Scalar    | optional      | Name of the Type of the ObjectType or the VariableType          |
| TypeNodeID           | ExtendedNodeId | Scalar    |               | NodeId of the Type of the ObjectType or the VariableType        |
| AdditionalBrowsePath | String         | Scalar    | optional      | If additional BrowsePath exist they can be covered here         |
| AddtionalReference   | KeyValuePair   | Array     | optional      | Additional Reference from the object. For example GenerateEvent |
| Description          | String         |  Scalar   |   optional    | Description as definied for the description field in PArt 14    |

**Example**
```
{
  "Namespaces": [
      "http://opcfoundation.org/UA/",
      "urn:DEMO-5:UA Sample Server",
      "http://opcfoundation.org/UA/DI/",
      "http://opcfoundation.org/UA/Machinery/",
      "http://opcfoundation.org/UA/IA/",
      "http://opcfoundation.org/UA/MachineTool/",
      "urn:Demo:MachineTool:myMachine/"
    ],
    "StructureDataTypes": "...",
  "Name": "5:Production.5:ActiveProgram.5:State",
  "Description": {
    "Type": "5:ProductionProgramStateMachineType",
    "TypeNodeID": "nsu=http://opcfoundation.org/UA/Machinery/;i=58997",
    "AddtionalReference": [
      {"GeneratesEvents":"nsu=http://opcfoundation.org/UA/Machinery/;i=3444"}
    ]
  },
  "Fields": [{
	"Name" : "http://opcfoundation.org/UA/Machinery/#name"
	"Description : "as in Part 14"
	"FieldFlags : "as in Part 14"
	"BuiltInType : "12"
	"DataType : {"id: 12"}
	"ValueRank : -1
	"ArrayDimensions : "as in Part 14"
	"MaxStringLength : "as in Part 14"
	"DataSetFieldId : " as in Part 14"
	"Properties: "not used"
  },{
	"Name" : "http://opcfoundation.org/UA/Machinery/#NumberInList"
	"Description : "as in Part 14"
	"FieldFlags : "as in Part 14"
	"BuiltInType : "5"
	"DataType : {"id: 5"}
	"ValueRank : -1
	"ArrayDimensions : "as in Part 14"
	"MaxStringLength : "as in Part 14"
	"DataSetFieldId : " as in Part 14"
	"Properties: "not used"
  }]
}
```

## DateSet
The DataSet follows the MetaData and other definitions of the spec.
A DataSet for the umati Dashboard need to contain at least the Payload as RowData and a DataSet Message Header with the following fields:
* Timestamp
* Status

**Example:**

```
{
  "Timestamp": "2021-09-27T18:45:19.555Z",
  "Status": 1073741824,
  "Payload": {
    "Name": "Basic Program",
    "NumberInList": 0
  }
}
```
