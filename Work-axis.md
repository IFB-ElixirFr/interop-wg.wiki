# WAVES: a Web Application for Versatile Enhanced Bioinformatic Services
[Waves](http://www.atgc-montpellier.fr/waves/)

## Proof of concept of structured data implementation

### Type of implementation
Testing implementations of structured data in Waves web page using:
* [Microdata](https://www.w3.org/TR/microdata/)
* [JSON-LD](https://structuredseo.com/how-to-markup-structured-data-with-json-ld/) in <script></script>

Uppon testing, we are thinking that it is easier to use JSON-LD for a first implementation in an already existing web application.

### Ontology used
First, we are testing basic implementation of [Schema.org](https://schema.org) Ontology.  
We are looking forward to use [BioSchema.org](https://bioschemas.org) which is more domain specific.

### First implementation

At the time we are in discussion to determine which classes, properties and associated values we will first implement.

Classe and preperties used:
* [SoftwareApplication](https://schema.org/SoftwareApplication)
    - [name](https://schema.org/name): Waves
    - [description](https://schema.org/description): ?
    - [url](https://schema.org/url): http://www.atgc-montpellier.fr/waves/
    - [applicationCategory](https://schema.org/applicationCategory): WebApp ?
    - [operatingSystem](https://schema.org/operatingSystem): Linux ?

# FAIRMetrics

## Resources

[FAIRMetrics Github](https://github.com/FAIRMetrics/Metrics)
[FAIRMetrics publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6018520/)

## Testing FAIRMetrics evaluating many DOIs/URLs from different resources

Resources tested:
* Zenodo
* Pubmed
* PANGEAE
* Uniprot 

## Script developped to call FAIRMetrics using smartapi

https://github.com/IFB-ElixirFr/interop-wg/tree/master/fairmetrics_interface_tests

# IFB Catalog

Working on the implementation of structured and linked data in the IFB resources catalog.

# Survey about needs and practices concerning FAIRdata of IFB platforms in France

## Purpose

We are creating a survey that is aimed at evaluating the means in place to follow FAIR principles in platforms that are part of IFB.

## Results

Not available yet.