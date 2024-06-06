### In addition to the inherited properties, the **PileDriveHammer** object contains the following additional properties:
|                                                       Property or Attribute Name<br/>Type                                                       	| Definition 	| Cardinality 	|
|:-----------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|
|          hammerKind<br/>[gml:CodeType](https://diggsml.org/docs/latest/gml3_2Profile_diggs_xsd_Complex_Type_gml_CodeType.html#CodeType)         	|            	| 0..1        	|
|          hammerType<br/>[gml:CodeType](https://diggsml.org/docs/latest/gml3_2Profile_diggs_xsd_Complex_Type_gml_CodeType.html#CodeType)         	|            	| 0..1        	|
|         hammerAction<br/>[gml:CodeType](https://diggsml.org/docs/latest/gml3_2Profile_diggs_xsd_Complex_Type_gml_CodeType.html#CodeType)        	|            	| 0..1        	|
| ratedEnergy<br/>[eml:EnergyMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_EnergyMeasureExt.html#EnergyMeasureExt) 	|            	| 0..1        	|
|  ratedStroke<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	|
|    ramWeight<br/>[eml:ForceMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_ForceMeasureExt.html#ForceMeasureExt)   	|            	| 0..1        	|
|  hammerWeight<br/>[eml:ForceMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_ForceMeasureExt.html#ForceMeasureExt)  	|            	| 0..1        	|
|   anvilWeight<br/>[eml:ForceMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_ForceMeasureExt.html#ForceMeasureExt)  	|            	| 0..1        	|
|     pistonArea<br/>[eml:AreaMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_AreaMeasureExt.html#AreaMeasureExt)    	|            	| 0..1        	|
|                                                  strikerPlate<br/>[StrikerPlatePropertyType](#StrikerPlatePropertyType)                                                  	|            	| 0..1        	|
|                           blowsPerMinuteMin<br/>[positiveInteger](https://www.w3.org/TR/xmlschema-2/#positiveInteger)                           	|            	| 0..1        	|
|                           blowsPerMinuteMax<br/>[positiveInteger](https://www.w3.org/TR/xmlschema-2/#positiveInteger)                           	|            	| 0..1        	|
### StrikerPlatePropertyType
#### Contains one StrikerPlate object with the following properties:
|                                                   Property or Attribute Name<br/>Type                                                   	| Definition 	| Cardinality 	|
|:---------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|
|                                            @gml:id<br/>[ID](https://www.w3.org/TR/xmlschema-2/#ID)                                            	|            	| 0..1        	|
|    weight<br/>[eml:ForceMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_ForceMeasureExt.html#ForceMeasureExt)    	|            	| 0..1        	|
|  diameter<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	|
| thickness<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	|