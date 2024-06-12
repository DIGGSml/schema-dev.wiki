### In addition to the inherited properties, the **SteelHPile** object contains the following additional properties:
```mermaid 
classDiagram
      Animal <|-- Duck
      Animal <|-- Fish
      Animal <|-- Zebra
      Animal : +int age
      Animal : +String gender
      Animal: +isMammal()
      Animal: +mate()
      class Duck{
          +String beakColor
          +swim()
          +quack()
      }
      class Fish{
          -int sizeInFeet
          -canEat()
      }
      class Zebra{
          +bool is_wild
          +run()
      }
```


|                                                         Property or Attribute Name<br/>Type                                                         	| Definition 	| Cardinality 	| 
|:---------------------------------------------------------------------------------------------------------------------------------------------------:	|------------	|-------------	|
|   flangeLength<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)  	|            	| 0..1        	| 
| flangeThickness<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt) 	|            	| 0..1        	| 
|   webThickness<br/>[eml:LengthMeasureExt](https://diggsml.org/docs/latest/MeasureType_xsd_Complex_Type_eml_LengthMeasureExt.html#LengthMeasureExt)  	|            	| 0..1        	| 
|                                            splices<br/>[SpliceArrayPropertyType](https://github.com/DIGGSml/schema-dev/wiki/ConcretePile#SpliceArrayPropertyType)                                           	|            	| 0..1        	| 