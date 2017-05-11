Validator: http://shacl.org/playground/

[3.1 Policy](3.1-Policy):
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
