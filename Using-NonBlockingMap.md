# Introduction

The nonblockingmap adapter supports non-blocking calling of other webservices in a similar fashion as the navajomap adapter.
Also navajomap supports asynchronous/non-blocking calling of other webservices. The difference is that the navajomap non-blocking calls are handled in an internal thread pool. The nonblockingmap uses a Kafka topic to implement the non-blocking call. The use of Kafka allows for handling of the _called webservice_ by another navajo instance and it prevents the loss of service calls due to the persistent nature of Kafka topics.
It is adviced to use nonblockingmap adapter for non-blocking calls to other webservices whenever the response of the called webservice is not relevant for further processing by the _caller webservice_.

# Configuration
In order to use the nonblockingmap the following cfg files needs to be present in the config/ folder: `navajononblockingmapadapter.cfg`
The navajo instance that needs to handle the called webservice requires the following cfg file to be present in the config/ folder: `navajo.enterprise.nonblockingmap.runtime.cfg`.

Without any configuration settings the topic that is used in Kakfa will be a default topic name. In addition, the so called _consumer group_ will also be single default one. This means that multiple consumers/subscribers to the Kafka topic will not result in duplicate service calls. For typical use cases this will suffice. In case a specific topic name or consumer group name needs to be defined this can be done in the two config files. 

The config file `navajononblockingmapadapter.cfg` supports only a single optional property, `topic`. 

The config file `navajo.enterprise.nonblockingmap.runtime.cfg` supports only a two optional properties, `topic` and `group`.

# Alternative Navajo servers

It is possible to execute the called webservice on a specific server. In this case the called webservice call is still consumed by some kafka subscriber in the defined consumer group, but the actual webservice is then redirected to the defined server. Servers can be defined in two ways, either by specifying a resource or by explictly defining a server in the nonblockingnavajomap definition.

The nonblockingnavajomap adapter can be used with a specific resource. The resource that is referred to using property `resource`:

`<map.nonblocking resource="'some_navajo_server'">`

The resource defines which Navajo server to use to execute the _called webservice_ on. The resource must be defined in the resources.xml config file:

`
<message name="some_navajo_server">
    <property name="type" value="navajo"/>
    <property name="server" value="https://some-navajo-server.dexels.com/Postman"/>
    <property name="username" value="demo"/>
    <property name="password" value="demo"/>
</message>
`

In addition the attribute `server` can be used to directly define a server:

`<map.nonblocking server="'https://some-navajo-server.dexels.com/Postman'">`


# Example use
`<navascript>

    <message name="NonBlockingMapOut">    
        <map.nonblocking>
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'basic'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking sendThrough="false">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'sendThroughIsFalse'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking sendThrough="true">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'sendThroughIsTrue'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking useCurrentOutDoc="false">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'useCurrentOutDocIsFalse'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking useCurrentOutDoc="true">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'useCurrentOutDocIsTrue'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking resource="'myself'">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'resourceIsMyself'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

        <map.nonblocking server="'http://localhost:9090/navajo'">
            <nonblocking.createproperty name="'/info/text'" type="'string'" value="'serverIsLocalhost'" />
            <nonblocking.callwebservice name="'test/Issue515/NonBlockingMapCallee'" />
        </map.nonblocking>

    </message>

</navascript>`