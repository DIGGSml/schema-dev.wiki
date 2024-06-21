### The SteelPipePile object is a concrete representation of a steel pipe pile, and inherits properties from AbstractLinearInstallation and AbstractPile

For comments/feedback on the elements below or to propose properties that are missing, create a post on the **[Deep Foundations: Schema Discussion](https://github.com/orgs/DIGGSml/discussions/1)**.

*(Click on links in the diagram to view details of the properties of each object)*

```mermaid 
classDiagram
direction LR
AbstractLinearInstallation <|-- AbstractPile
AbstractPile <|-- SteelPipePile
Splice "0..*" --* "1" SteelPipePile 
class AbstractLinearInstallation["<a href='https://github.com/DIGGSml/schema-dev/wiki/Properties-Common-To-All-Pile-Objects'>AbstractLinearInstallation</a>"]{
<<abstract>>
+ @gml:id:ID [1]
+ gml:description:StringOrRefType [0..1]
+ gml:identifier:CodeWithAuthorityType [0..1]
+ gml:name:Codetype [1..*]
+ internalIdentifier:CodeWithAuthorityType [0..1]
+ status:CodeType [0..1]
+ implementationStatus:CodeType [0..1]
+ associatedFile:AssociatedFile [0..*]
+ role:Role [0..*]
+ remark:Remark [0..*]
+ investigationTarget:InvestigationTargetEnumExtType [1..*]
+ projectRef:FeatureReferenceType [1]
+ originalProjectRef:FeatureReferenceType [0..1]
+ associatedProjectRef:FeatureReferenceType [0..*]
+ programRef:FeatureReferenceType [0..1]
+ environment:Environment [0..*]
+ otherSamplingFeatureProperty:Parameter [0..*]
+ locality:Locality [0..1]
+ referencePoint:PointLocation [1]
+ localCoordinates:LocalCoordinate [0..1]
+ centerline:LinearExtent [1..*]
+ linearReferencing:LinearSpatialReferenceSystem  [1..*]
+ plunge:PlaneAngleMeasure [0..1]
+ bearing:BearingType [0..1]
+ samplingFeatureRef:FeatureReferenceType [1]
+ installationConstructionEvent:InstallationEvent [0..*]
}
class AbstractPile["<a href='https://github.com/DIGGSml/schema-dev/wiki/Properties-Common-To-All-Pile-Objects#AbstractPile'>AbstractPile</a>"]{
<<abstract>>
+ whenInstalled:TimeInterval [0..1]
+ groundSurfaceElevation:PointLocation [1]
+ cutoffElevation:PointLocation [1]
+ jettingElevation:PointLocation [0..1]
+ totalPileLength:LengthMeasure [0..1]
+ tipDeviationNorth:LengthMeasure [0..1]
+ tipDeviationEast:LengthMeasure [0..1]
+ weightPerLength:ForcePerLength [0..1]
+ lengthAboveGS:LengthMeasure [0..1]
+ lengthBelowGS:LengthMeasure [0..1]
+ lengthNonFriction:LengthMeasure [0..1]
+ intervalData:IntervalData [1..*]
+ productionPile:boolean [0..1]
+ testPile:boolean [0..1]
+ nominalCapacity:ForceMeasure [0..1]
+ finalTipElevation:LengthMeasure [0..1]
}
class SteelPipePile["<a href='https://github.com/DIGGSml/schema-dev/wiki/SteelPipePile#Properties-specific-to-SteelPipePile'>SteelPipePile</a>"]{
+ wallThickness:LengthMeasure [0..1]
+ openEnded:boolean [1]
+ concreteFilled:boolean [0..1]
+ soilPlugDepth:LengthMeasure [0..1]
+ soilPlugElevation:PointLocation [0..1]
+ splices:Splice [0..*]
}
class Splice["<a href='https://github.com/DIGGSml/schema-dev/wiki/ConcretePile#splicearraypropertytype'>Splice</a>"]{
+ @gml:id [0..1]
+ spliceNumber:positiveInteger [0..1]
+ spliceType:CodeType [0..1]
+ spliceLocation:PointLocation [1]
}

```
<div align="center"><b>Cross-section view of SteePipePile</b></div>
<div align="center"><img src="https://github.com/DIGGSml/schema-dev/assets/26747679/51fc66eb-8da0-4fab-a4ca-5a691f968e48" width="400"></div>

### Properties specific to SteelPipePile:

|                                                          Property or Attribute Name<br/>Type                                                          	| Definition 	| Cardinality 	|   	|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|---	|
|   wallThickness<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)   	|            	| 0..1        	|   	|
|                                        openEnded<br/>[boolean](https://www.w3.org/TR/xmlschema-2/#boolean)                                       	|            	| 1        	|   	|
|                                        concreteFilled<br/>[boolean](https://www.w3.org/TR/xmlschema-2/#boolean)                                       	|            	| 0..1        	|   	|
|   soilPlugDepth<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)   	|            	| 0..1        	|   	|
| soilPlugElevation<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	|   	|
|                                            splices<br/>[SpliceArrayPropertyType](https://github.com/DIGGSml/schema-dev/wiki/ConcretePile#SpliceArrayPropertyType)                                            	|            	| 0..1        	|   	|