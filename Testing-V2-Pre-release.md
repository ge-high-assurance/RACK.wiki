Some of the issues listed here are of minor nature that can be addressed in next release.
* there is no textual description for hasAttribute in PROV-S.sadl
* do we want to add notes for belief, disbelief, uncertainty
* The 2nd column header in "query Control Flow From Function" is incorrect. It currently shows as "generatedAtTime".
* The query "query System Structure" 
    * returns "partOf" relationship for Turnstile as well as from MIL-STD-881D. The query can be constrained to Turnstile system before running it. Should we add this as a note somewhere?
    * The description for this query in "Nodegroup" is "Find system component associated with the hazards" which is not correct. 
    * For future: we may add another query that indeed does "Find system component associated with the hazards"
* in the rendered documentation from RACK, it is hard to notice that the "folded" sections for Linux/Mac/Windows/Virtualbox/HyperV (e.g. in "Install-a-Virtual-RACK-Box") are clickable.  This is not critical.