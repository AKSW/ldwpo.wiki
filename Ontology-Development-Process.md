This page describes the methodological approach used to develop the LDWPO.
The ontology development process is the result of the combination of some methodological
artifacts and best practices from On-to-Knowledge, METHONTOLOGY
, and Ontology Development 101 Guide. In a nutshell, this
combination is based on:
* **On-to-Knowledge** contributes to the specification activity, by applying
competence questions to confirm the purpose and scope of an ontology.
* * Ontology Development 101 defines an interactive process in an ontology development.
– METHONTOLOGY suggests a set of artifacts to document and evaluate
the ontology development process.
Based on these features, the process is organized into four main activities,
which in their turn can be decomposed into tasks:
1. Ontology Specification activity defines ontology development costs, taking
into account:
– The purpose identification underlies why ontology has to be developed
in regard to the existing ontology space.
– The scope identification answers the general questions as “who are
the users?”, “what are the intention for using it?”, and so on.
– The knowledge source identification enumerates books, papers, dictionaries,
and other sources with relevant information.
– The reuse consideration selects existing ontologies and vocabularies
as candidates to provide established pieces of knowledge.
2. Knowledge Acquisition activity comprehends the conceptualization and
formalization stages in an ontology development process. Knowledge acquisition
could be seen as the point of major interaction among the knowledge
engineers and domain experts. Here, most of ontology’s elements are listed
and defined. Interactively, it considers the following tasks:
– Competence questions generation includes interviewing the domain
experts, asking them to elaborate the questions that the ontology must
answer. It is an easy way to get/understand the terms, relationships used
in a particular domain.
– The terms listing takes into account the competence questions, enumerating
the common vocabulary used by the domain experts.
– Searching terms in knowledge sources considers the knowledge
sources, enumerating common terms from the domain that did not appear
in the set of competence questions.
– The terms classification and definition arranges the consensual
knowledge of the domain, classifying the terms as classes, object properties,
data properties, instances, or restrictions. In addition, it is needed to
define the terms in natural language, resulting on an established consensus
about the meanings.
6 Sandro Rautenberg et al.
– The hierarchy definition organizes the classes as a tree once the terms
are classified (in a similar fashion as in Object Oriented Programming).
Also takes care on inheritance of the data and object properties.
– The restrictions mapping verifies the rules that can restrict the content
of data or object properties for each class.
– The object properties mapping assembles, for each class, the terms
considered object properties that explicitly show the relationship from a
particular class to another class(es) of the domain.
– The data properties mapping aggregates, for each class, the terms
considered data properties that explicitly are features of the class.
– The object properties refinement sets up the functionality, transitivity,
symmetrical, and reflexive features for each object property.
– The data properties refinement defines the supported datatype and
its functionality feature for each data property.
3. Ontology Implementation activity with minor interaction with domain
experts is reserved to:
– The instances creation specifies the terms considered as samples of
each class.
– The data properties allocation assigns the value(s) of internal properties
for each instance.
– The object properties allocation connects a particular instance to
the other instances of the domain.
4. Ontology Verification activity is related to check if an ontology meets
the requirements by:
– The knowledge sources consideration compares the consistency of
the represented knowledge in the ontology to the accepted understanding
of the domain based on the knowledge sources.
– The initial framework consideration confirms the accuracy and completeness
of the ontology, taking into account the purpose, scope, and
competence questions.
– Use cases consideration inspects the usefulness of the ontology by
simulating some scenarios.
Computationally, to support the ontology development process, the Neon
Toolkit4 was utilized. To verify the applicability of the LDPO, we adopt it for
the real-world use cases: (a) the publication of historical data of a Brazilian
scientometric score as Linked Data5
, the Qualis Index; and (b) RDF data publication
workflow in the context of ITMOLOD project6 as well as example LIMES
interlinking use case. In the next section, the development of the LDPO is
appropriately discussed.