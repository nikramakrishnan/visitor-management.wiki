A visitor entry is a record of a person visiting someone or somewhere.
 
***
# Adding a Visitor Entry

A visitor entry can be added using the `/v1/add/` edge.  

## Request

The request should be a 
```
POST /v1/add/
     ?cardno={card-number}
     &name={visitor-name}
     &mobile={mobile-number}
     &purpose={value}
     &image={image-data}
     &access_token={token}
```  
