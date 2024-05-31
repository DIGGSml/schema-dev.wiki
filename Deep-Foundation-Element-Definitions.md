# Pile Elements

DIGGS Attribute | AGS Attribute | Type | Additional requirements | Required? | Description / usage
-- | -- | -- | -- | -- | --
 | [elementID](https://github.com/DIGGSml/schema-dev/issues/53) | string | identifier | Required | Pile/wall element reference. Must be unique within a file. May be referenced by other objects, e.g. agspileTest.
  | elementUUID | string |   |   | Universal/global unique identifier (UUID) for the element. This is optional and is not referenced anywhere else in the schema, but it may be beneficial to include this to help with data control and integrity.
  | elementAssetID | string |   |   | Unique asset ID for the element
  | designElementID | string | reference to elementID of agspileDesign object |   | Reference to elementID of agspileDesign object for corresponding pile in design schedule, if applicable



- #53



































