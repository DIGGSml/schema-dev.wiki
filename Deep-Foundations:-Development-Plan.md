
For comments/feedback create a post on the **[Deep Foundations: Schema Discussion](https://github.com/orgs/DIGGSml/discussions/1)**.

*(Click on links in the diagram to view details of the properties of each object)*



> *Notes from meeting on April 26, 2024*


Is there anything from the [AGS Schema](https://www.ags.org.uk/data-format/ags-piling-draft/) that we can adopt? 

## Action items:

1. Nick and Dan to define the base elements/objects and how they are related (lessons learned from grouting schema may apply here)
2. build on base objects  
   a. properties / types of piles (driven steel pipe piles first, drilled/bored foundations next, CFA, etc.)  
   b. installation: pile driving criteria, including all hammer information, energies, saxemeter data, etc. (aka. construction activity)  
   c. PDA instrumentation  
   d. CAPWAP  

<br />

## High level structure:

```
DIGGS_DFND_Schema/
├── Capacities
├── Installation
├── Properties
└── Testing
```

<br />

## Capacity data

CAPWAP:
- do we capture data for all waveforms?
- will PDI software export to DIGGS?
- there may be similarities to the Geophysics schema



