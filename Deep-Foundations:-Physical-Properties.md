_NOTE: This is an ongoing project and all associated pages will be updated frequently until the updated schema is released. Click [here](https://github.com/DIGGSml/diggs-schema/wiki/Deep-Foundations) to go back or [here](https://github.com/DIGGSml/diggs-schema/issues/new) to create a new ticket with any comments._

<br>

The following schematic presents a simplified view of a pile. All spatial information can be captured by inheriting the related types that already exist in DIGGS. All other information will require new definitions, _mostly_. There are existing types that could be inherited and extended.

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_typical _profile_20210304.png" alt="typical profile" width="400px">
  <br>
  <figcaption>Typical profile view</figcaption>
</p>

<br>

# Types of Deep Foundations

(not to be confused with schema types)

The amount of information that must be captured to adequately represent a deep deep foundation element varies depending on the type. Below is a series of schematics presenting each type. This should help in identifying some of the required properties.

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_hpile_20210304.png" alt="hpile" width="450px">
  <br>
  <figcaption>Steel H-Piles</figcaption>
</p>

<br>

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_pipepile_20210304.png" alt="pipe pile" width="450px">
  <br>
  <figcaption>Pipe Piles (Open and Closed Ended)</figcaption>
</p>

<br>

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_concretepile_20210304.png" alt="concrete pile" width="450px">
  <br>
  <figcaption>Concrete Piles (All Sections)</figcaption>
</p>

<br>

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_timberpile_20210304.png" alt="timber pile" width="450px">
  <br>
  <figcaption>Timber Piles</figcaption>
</p>

<br>

<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_cippile_20210304.png" alt="CIP pile" width="450px">
  <br>
  <figcaption>Cast-in-Place Piles</figcaption>
</p>

<br>

# Translating Pile Properties to DIGGS

Clearly each pile type has a different set of required and optional properties. Perhaps the best DIGGS implementation is to create an abstract deep foundation complex type that will define all common properties and then create new complex types for each pile type than will extend the abstract type.

