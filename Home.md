### 3.1 Policy
* A Policy MUST include the uid identification of the Policy.
* A Policy MUST include the permission and/or prohibition Rule.

````turtle
odrl:PolicyShape
    a sh:NodeShape ;
    sh:targetClass odrl:Policy ;
    sh:nodeKind sh:IRI ;
    sh:property [
        sh:path [ 
            sh:alternativePath ( odrl:permission odrl:prohibition ) 
        ] ;
        sh:minCount 1 ;
    ] .
````

### 3.1.3 Offer
* An Offer MUST include at least one Rule. (covered by `odrl:PolicyShape`)
* An Offer MUST include at least one Party with assigner functional role.

````turtle
odrl:OfferShape
    a sh:NodeShape ;
    sh:targetClass odrl:Offer ;
    sh:or ( odrl:topAssignerMinShape odrl:nestedAssignerMinShape ) .

odrl:topAssignerMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:assigner ;
        sh:minCount 1 ;
    ] .

odrl:nestedAssignerMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:permission ;
        sh:node odrl:topAssignerMinShape ;
    ] ;
    sh:property [
        sh:path odrl:prohibition ;
        sh:node odrl:topAssignerMinShape ;
    ] .
````

### 3.1.4 Agreement
* An Agreement MUST include at least one Rule. (covered by `odrl:PolicyShape`)
* An Agreement MUST include at least one Party with assigner functional role.
* An Agreement MUST include at least one Party with assignee functional role.

````turtle
odrl:AgreementShape
    a sh:NodeShape ;
    sh:targetClass odrl:Agreement ;
    sh:or ( odrl:topAssigneeMinShape odrl:nestedAssigneeMinShape ) ;
    sh:or ( odrl:topAssignerMinShape odrl:nestedAssignerMinShape ) .

odrl:topAssigneeMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:assignee ;
        sh:minCount 1 ;
    ] .

odrl:nestedAssigneeMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:permission ;
        sh:node odrl:topAssigneeMinShape ;
    ] ;
    sh:property [
        sh:path odrl:prohibition ;
        sh:node odrl:topAssigneeMinShape ;
    ] .

odrl:topAssignerMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:assigner ;
        sh:minCount 1 ;
    ] .

odrl:nestedAssignerMinShape
    a sh:NodeShape ;
    sh:property [
        sh:path odrl:permission ;
        sh:node odrl:topAssignerMinShape ;
    ] ;
    sh:property [
        sh:path odrl:prohibition ;
        sh:node odrl:topAssignerMinShape ;
    ] .
````

### 3.2 Asset
* An Asset MUST have a uid identification of the Asset using an IRI.

````turtle
odrl:AssetShape
    a sh:NodeShape ;
    sh:targetObjectsOf odrl:target ;
    sh:nodeKind sh:IRI .
````