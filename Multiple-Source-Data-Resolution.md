# Problem Statement
Ingestion of RACK data (THINGs) for multiple sources results in the need for an automated method to resolve data from multiple sources into a single coherent model. 

_NOTE: THINGs is used to generically as it talk about the RACK data from multiple sources as that is the base class from the ontology. While most conversations on this topic have centered around ENTITYs, the same issues could apply to a AGENT or ACTIVITY. As a result the common class of THING is used within this document_

# Assumptions
1. Source Material are typical “Engineering” type documents
    * THINGs being derived from document will have a locally unique identifier
    *  The same THING referenced multiple times in the same source material then the same identifier is used.
1. Source Materials with references to THINGs in different source materials will have clear associations between shared THINGs. Unclear associations are extremely rare and can be handled with special inputs/user actions.
    * A clear association is where a shared, unique, systematically defined association between THINGs can be identified
      * [SYS.REQ-123]\D
      * SYS.REQ-123
      * REQ-123

    * Unclear associations would be any difference that a shared, unique, systematically defined association between THINGs that should be related cannot be identified 
      * Nav System IO 
      * Input / Output
1. The resolution association between source materials can be provided by the user at a class level.
    * The fact that HLR Doc has references to SLRs that are defined in the SLR Doc can be provided by the user. A unique relationship for each SLR in the HLR Doc to the associated SLR in the SLR Doc will not be provided.
1. Source Materials must be allowed to be ingested one at a time.
1. Order of Ingestion of source materials must be independent.
1. Each THING will have a single prime source that will be identifiable.

# CTQs
  * Fidelity- Ingested data needs to maintain all the information provided in the original source data.
  * Speed- Ingestion should be responsive (seconds to minutes, not hours) . 
  * Scalable – Ingestion should be work on both large and small data sets.
  * Transparency- Users should be able to identify when ingestion was successful and any errors should be made apparent to the user with actionable error messages to help the user correction the error.

# Use Cases

   User ingests THINGs identified from a document (Doc1), this document references THINGs that are sourced from a different document (Doc2). Doc2 has been previously ingested and all references in Doc1 can be match to the THINGs in Doc2.

   User ingests THINGs identified from a document (Doc1), this document references THINGs that are sourced from a different document (Doc2). Doc2 has been not been previously ingested and references in Doc1 are to not yet defined THINGs.

   User ingests THINGs identified from a document (Doc1), this document references THINGs that are sourced from a different document (Doc2). Doc2 has been been previously ingested and some references in Doc1 can be matched to THINGs in Doc2; other references are not found and these references in Doc1 are to not yet defined THINGs.

   User re-ingests THINGs identified from a document (Doc1), THINGs in this document are referred to by different document (Doc2). THINGs that are not in the new Doc1 are referenced by Doc2.


# Approach

# Requirements

