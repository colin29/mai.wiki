#### Instance

Fields:

##### CNoun: 
//The title of the CNoun the Instance is an instance of. empty string "" means that instance is not based off a common noun, does not inherit Relations, and starts as a completely generic Instance. Meaning-wise, a generic Instance is a single "thing", to which we later add information to.

##### Difference between the IS_A relation CNoun represents and the IS_A relations contained in mRelations:

An Instance also has a list of Relations, which can hold, among other types, "IS A" type relations.
Consider an example of Bob the Human.
bob.cNoun is "Human"
bob.mRelations contains "Bob IS_A Human", as well as maybe other IS A relations. 

cNoun is the CNoun which Bob will inherit "members" from (not implemented yet).
mRelation holds all the logical IS_A relations, which concerned parties can check for the presence of or modify. Naturally, mRelations will contain a Relation corresponding to the cNoun.

