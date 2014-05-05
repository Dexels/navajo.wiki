To pass on a complete message through NavajoMap, there are two structures: useCurrentMessages and copyInputMessages. This page will illustrate their use.

### useCurrentMessages ###
This attribute, which expects a comma-seperated String as value, allows to pass on messages from the current OUTPUT document to the to-be-called webservice. It is an alternative to using 'useCurrentOutDoc', which effectively passes on All messages. 


### copyInputMessages ###
This attribute, which expects a comma-seperated String as value, allows to pass on messages from the current INPUT document to the to-be-called webservice. It is an alternative to using 'navajomap.createproperty' (which needs to be called for each attribute) or the CopyMessage adapter. 