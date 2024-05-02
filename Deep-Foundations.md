Transmitting complete deep foundation project files that include details on site conditions using current methods can be described at best as a not-so-straightforward task. Extending the DIGGS schema (version 2.5.a as of this writing) to include deep foundation data will enable transmitting complete records in a single file.

We invite all interested individuals to offer suggestions on what pile properties should be captured along with testing and installation methods and data. Please navigate [here](https://github.com/DIGGSml/diggs-schema/issues/new) and create a new ticket with your comments.

This page will present details on the methods and properties that have been identified and examples of implementation in the DIGGS schema.

The effort to extend the schema is based on best practices, experience with various load test databases and input from deep foundation experts.


# Overview

Work is already underway for DIGGS 2.6 to accommodate rock grouting data. It is possible that 2.6 will also handle deep foundation data but this might be pushed to 2.7. As a first step, an exhaustive search has been performed for the necessary properties that should be included in the schema. These are grouped into four categories as shown below; **physical properties**, **installation methods/data**, **testing methods/data** and **capacities**.


<p align="center">
  <img src="https://storage.googleapis.com/diggs/deep-foundations/diggs_dfnd_overview_20210304.png" alt="overview" width="500px">
  <br>
  <figcaption>Rough schematic of planned schema expansion</figcaption>
</p>



# List of Properties

Working document for definitions is hosted [here](https://haleyaldrich-my.sharepoint.com/:x:/p/nmachairas/EeXq7y1xFuRGgDS3G_B7E6cBlMOyhcFeTvgueKRWAl7_Rg?e=9OQv7u) and the high-level diagram is located [here](https://lucid.app/lucidchart/d27aa88a-361f-4edb-93fc-4bdc445f9e27/edit?viewport_loc=1133%2C-1048%2C4126%2C2944%2CsCwwJt1Fnr.b&invitationId=inv_7c851aef-f61f-4e34-b1de-bbbf80241288).

The search for properties to be added to the DIGGS schema included publicly available load test databases, private load test databases, publications and input from industry experts, and is still ongoing. If you have identified any missing values from this list, please navigate [here](https://github.com/DIGGSml/diggs-schema/issues/new) and create a new ticket with your comments. A lot of the properties and many schematics are derived from the doctoral dissertation, Machairas, N. (2020). "Assessment of Pile Design Methods Using Advanced Data Analytics".

The list is long and the content is divided in subpages in order to make navigation easier. Use the sidebar on the right or the links below.

1. **[Physical Properties](https://github.com/DIGGSml/diggs-schema/wiki/Deep-Foundations:-Physical-Properties)**