Example token in mongodb:

    {
      "_id" : ObjectId("54297bbe967a065f44adf9e8"),
      "token" : "23456789",
      "expire" : ISODate("2014-11-24T14:57:13.914Z"),
      "clientId" : "12345",
      "user" : {
        "PERSON_EXTERNALID" : "CHGP12Y",
        "TEST" : "Boom"
      },
      "scopes" : [
        "PERSON"
      ],
      "username" : "aap",
      "password" : "noot"
    }

Insert statement:

    db.tokens.insert({"token":"23456789","expire":ISODate("2014-11-24T14:57:13.914Z"),"clientId":"12345",user: {"PERSON_EXTERNALID":"CHGP12Y","TEST":"Boom"},"scopes":["PERSON"],username:"aap",password:"noot"})

The important parts:

  - token: This should be unique and hard to guess (so this is a bad example)
  - clientId: Should match a clientId record (see below)
  - user: Can contain any key value data, can be resolved using '$' expressions in articles
  - scopes: The required scopes. The toplevel scope of an article can require a certain scope (see article example below)


Example client regisration:

    {
      "_id" : ObjectId("54296e1b967a065f44adf9e5"),
      "clientId" : "12345",
      "clientDescription" : "Aap",
      "redirectUrlPrefix" : "",
      "username" : "monkeyuser",
      "password" : "monkeypass",
      "user" : {
      }
    }

Insert statement:

    db.clients.insert({"clientId" : "12345","clientDescription":"Aap","redirectUrlPrefix":"","username":"monkeyuser","password":"monkeypass","user":{}})

This entity is mostly important for OAuth, for now in the app, I don't think you'll need to bother much with it. Whats important:
  - username / password should match a navajo user
  - The empty user object is necessary, for now

Example article:

    <article scopes="PERSON">
      <value value="$TEST"/>
      <literal value="oempaloempa"/>
      <dumpuser/>
    </article>

- ```<value/>```: Will resolve a key from the 'user' part of the client registration OR the token.
- ```<literal/>```: Will add a literal value to the output (Always a string, I think)
- ```<dumpuser/>```: Will show all resolved values from the token / client store

