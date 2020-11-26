# Introduction

The nonblockingmap adapter supports non-blocking calling of other webservices in a similar fashion as the navajomap adapter.
Also navajomap supports asynchronous/non-blocking calling of other webservices. The difference is that the navajomap non-blocking calls are handled in an internal thread pool. The nonblockingmap uses a Kafka topic to implement the non-blocking call. The use of Kafka allows for handling of the _called webservice_ by another navajo instance and it prevents the loss of service calls due to the persistent nature of Kafka topics.
It is adviced to use nonblockingmap adapter for non-blocking calls to other webservices whenever the response of the called webservice is not relevant for further processing by the _caller webservice_.

# Configuration
In order to use the nonblockingmap the following cfg files needs to be present in the config/ folder: `navajononblockingmapadapter.cfg`
The navajo instance that needs to handle the called webservice requires the following cfg file to be present in the config/ folder: `navajo.enterprise.nonblockingmap.runtime.cfg`

# Example use
`<navascript>`

    `<message name="NonBlockingMapOut">    `
        `<map.nonblocking>`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'basic'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking sendThrough="false">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'sendThroughIsFalse'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking sendThrough="true">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'sendThroughIsTrue'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking useCurrentOutDoc="false">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'useCurrentOutDocIsFalse'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking useCurrentOutDoc="true">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'useCurrentOutDocIsTrue'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking resource="'myself'">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'resourceIsMyself'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<map.nonblocking server="'http://localhost:9090/navajo'">`
            `<nonblocking.createproperty name="'/info/text'" type="'string'" value="'serverIsLocalhost'" />`
            `<nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />`
        `</map.nonblocking>`

        `<property name="response" type="string" value="OK" direction="out" />`
    `</message>`

    `<methods>`
        `<method name="test/Issue515/InitNonBlockingMapCaller"/>`
    `</methods>`

`</navascript>`

