Proto Package mapping for Buf

| Proto Package  | Source     | Buf Registry       | Go Code
|----------------|------------|--------------------|---------
| o5.messaging   | o5-pb      | pentops/o5         | o5-go/
| o5.environment | o5-pb      | pentops/o5         | o5-go/
| o5.application | o5-pb      | pentops/o5         | o5-go/
| o5.auth        | o5-pb      | pentops/o5         | o5-go/
| o5.deployer    | o5-deploy-aws | N/A | o5-deploy-aws/gen/o5/deployer
| o5.github      | o5-deploy-aws | N/A | o5-deploy-aws/gen/o5/github
| psm.list      | protostate | pentops/listify    | protostate/gen
| psm.state     | protostate | pentops/protostate | protostate/gen
| j5.ext        | jsonapi    | pentops/jsonapi    | jsonapi/gen
| j5.types      | jsonapi    | pentops/jsonapi    | jsonapi/gen
| j5.*          | jsonapi    | N/A                | jsonapi/gen
