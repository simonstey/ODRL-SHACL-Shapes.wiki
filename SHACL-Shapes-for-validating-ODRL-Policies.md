Validator: http://shacl.org/playground/

[3.1 Policy](3.1-Policy)
* A Policy MUST include the uid identification of the Policy.
* A Policy MUST include the permission and/or prohibition Rule.

[3.1.3 Offer](3.1.3-Offer)
* An Offer MUST include at least one Rule. (covered by `odrl:PolicyShape`)
* An Offer MUST include at least one Party with assigner functional role.

[3.1.4 Agreement](3.1.4-Agreement)
* An Agreement MUST include at least one Rule. (covered by `odrl:PolicyShape`)
* An Agreement MUST include at least one Party with assigner functional role.
* An Agreement MUST include at least one Party with assignee functional role.

[3.2 Asset](3.2-Asset)
* An Asset MUST have a uid identification of the Asset using an IRI.

[3.3 Party](3.3-Party)
* A Party MUST have a uid identifier of the Party
* _A Party MUST have a function indicating the role undertaken by the Party._

[3.5 Rule](3.5-Rule)
* A Rule MUST have an Action via the action property. 

[3.5.1 Permission](3.5.1-Permission)
* A Permission MUST have an Asset via the target property. 

[3.5.2 Prohibition](3.5.2-Prohibition)
* A Prohibition MUST have an Asset via the target property. 

[3.5.3 Duty](3.5.3-Duty)
* _A Duty must only be associated with a Permission_

[3.6 Constraint](3.6-Constraint)
* A Constraint MUST have a leftOperand
* A Constraint MUST have an operator

[3.6.1 Atomic Constraint](3.6.1-Atomic-Constraint)
* An Atomic Constraint MUST have a leftOperand (covered by `odrl:ConstraintShape` [3.6 Constraint](3.6-Constraint))
* An Atomic Constraint MUST have an operator (covered by `odrl:ConstraintShape` [3.6 Constraint](3.6-Constraint))
* An Atomic Constraint MUST have either a rightOperand or rightOperandReference

[3.6.2 Compound Constraint](3.6.2-Compound-Constraint)
* A Compound Constraint MUST have a leftOperand (covered by `odrl:ConstraintShape` [3.6 Constraint](3.6-Constraint))
* A Compound Constraint MUST have a operator (covered by `odrl:ConstraintShape` [3.6 Constraint](3.6-Constraint))
* A Compound Constraint MUST have a rightOperand 
* The left and right operands MUST both be Atomic Constraints.
* The left and right operands MUST not be the same Atomic Constraint.
* The operator MUST only be of the values: `sh:or`, `sh:xor`, `sh:and`, `sh:andSequence`. 

[3.9 Policy Inheritance](3.9-Policy-Inheritance)
* The value of the inheritAllowed property MUST take one of the following values (true|false).