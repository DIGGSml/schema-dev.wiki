### In addition to the inherited properties, the **ConcretePile** object contains the following additional properties:
|                                                          Property or Attribute Name<br/>Type                                                          	| Definition 	| Cardinality 	|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|
|                                                shape<br/>[PileShapeEnumExtType](#PileShapeEnumExtType)                                                	|            	| 0..1        	|
|    hollowWidth<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)    	|            	| 0..1        	|
|   wallThickness<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)   	|            	| 0..1        	|
|     sideLength<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)    	|            	| 0..1        	|
|   soilPlugDepth<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)   	|            	| 0..1        	|
| soilPlugElevation<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	|
|                                            splices<br/>[SpliceArrayPropertyType](#SpliceArrayPropertyType)                                            	|            	| 0..1        	| 

### PileShapeEnumExtType
#### This type is an enumerated list of terms with the following values:
|      Value      	| Definition 	|
|:---------------:	|:---------------:|
| circular closed 	|            	|
|  circular open  	|            	|
|    hexagonal    	|            	|
|    octagonal    	|            	|
|  square hollow  	|            	|
|   square solid  	|            	|
|   Other: .{2,}  	|A value other than those in the list above can be entered by prefacing the value with "Other: "|
### SpliceArrayPropertyType
#### Contains one or more Splice objects with the following properties:

|                                                                   Property or Attribute Name<br/>Type                                                                  	| Definition 	| Cardinality 	|   	|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|---	|
|                                                         @gml:id<br/>[ID](https://www.w3.org/TR/xmlschema-2/#ID)                                                        	|            	| 0..1        	|   	|
|                                         spliceNumber<br/>[positiveInteger](https://www.w3.org/TR/xmlschema-2/#positiveInteger)                                         	|            	| 0..1        	|   	|
|             spliceType<br/>[gml:CodeType]([gml:CodeType](https://diggsml.org/docs/latest/gml3_2Profile_diggs_xsd_Complex_Type_gml_CodeType.html#CodeType))             	|            	| 0..1        	|   	|
| spliceLocation<br/>[PointLocationPropertyType](https://diggsml.org/docs/latest/Kernel_xsd_Complex_Type_diggs_PointLocationPropertyType.html#PointLocationPropertyType) 	|            	| 1           	|   	| 	