# Event-driven Components and Composition {#chapter:componentmodel}

::: epigraph
Covid Pandemic 2020: Stay home and flatten the curve

New York City
:::

## Chapter Outline {#chapter-outline .unnumbered}

## Learning Objectives {#learning-objectives .unnumbered}

After reading this chapter, the reader will be able to

-   describe event-driven asynchronous component model

-   discuss the design choices in component-based models

-   design and implement component-based ad hoc computing models

In this book, we present the algorithms following an asynchronous
event-driven composition model. This model is implemented in Python
language and the software is provided in the appendix. In this chapter,
the component model and the event-driven architecture of the
implementation is presented.

## Component Model

Initialization of a component and the general event handling mechanisms
are described in this section.

### Initialization of a Component

The basic abstraction of ad hoc computing is a component. A component is
a single-threaded process implemented in python where the thread waits
on a queue for accepting input events from other components. The
component model is shown in
Listing [\[code:ComponentModel\]](#code:ComponentModel){reference-type="ref"
reference="code:ComponentModel"}. Each component has a name and instance
number. The name and instance number together uniquely represent each
component instance. A component is an event-driven active process that
waits for an input event. From this perspective, a component is an
automaton. Any user-derived component has to inherit the
`ComponentModel` shown in
Listing [\[code:ComponentModel\]](#code:ComponentModel){reference-type="ref"
reference="code:ComponentModel"}.

``` {#code:ComponentModel .python language="Python" caption="ComponentModel class: the constructor." label="code:ComponentModel"}
class ComponentModel:
  ...
  def __init__(self, componentname, componentinstancenumber, num_worker_threads=1):
    self.eventhandlers = {}
    # If a component overwrites the __init__ method it has to call the \texttt{super}().__init__ method
    self.eventhandlers[EventTypes.INIT] = self.onInit
    self.eventhandlers[EventTypes.MFRB] = self.onMessageFromBottom
    self.eventhandlers[EventTypes.MFRT] = self.onMessageFromTop
    self.eventhandlers[EventTypes.MFRP] = self.onMessageFromPeer
    self.inputqueue = queue.Queue()
    self.componentname = componentname
    self.componentinstancenumber = componentinstancenumber
    self.num_worker_threads = num_worker_threads
    try:
      if self.connectors:
        pass
    except AttributeError:
      self.connectors = ConnectorList()

    self.registry = ComponentRegistry()
    self.registry.addComponent(self)

    for i in range(self.num_worker_threads):
      t = Thread(target=self.queuehandler, args=[self.inputqueue])
      t.daemon = True
      t.start()
```

Each component has a separate `eventhandlers` dictionary (hash table) to
which the event handlers are added on the initialization of the
component. The `ComponentModel` automatically adds the \"init\" event to
the `eventhandlers` dictionary. Note that the name of the event is
\"init\" and the function that will handle the \"init\" event is
`onInit`. The constructor of the `ComponentModel` executes the
following.

-   It initializes the `eventhandlers` dictionary. This dictionary
    allows us to develop generic component models and automata.

-   It adds the default events (INIT, MFRT, MFRB, and MFRP) to the event
    handlers. After all the components are created and initialized, the
    onInit function of all components will be triggered with the INIT
    event in a single shot. The default `onInit` implementation is a
    fake function. If the extended component does not implement it, the
    default `onInit` method will be called.

-   It creates an input queue. Each component has a single input queue
    that will be used by the connected components or the component
    itself to trigger events.

-   It initializes the `connectors` that allows us to connect components
    to each other for composing complex models. Although a developer may
    user other techniques for connecting components to each other, the
    default method for composition is to follow a stack architecture on
    which we will further elaborate in the following sections.

-   It adds itself to the `ComponentRegistry` which is a singleton class
    that keeps track of all instantiated components. The
    `ComponentRegistry` can be used globally to find a component in the
    composition.

-   It finally creates the thread that will listen to the input queue
    for input events. The `queuehandler` function is going to handle the
    events and call the associated event handler. It is possible to
    extend the `ComponentModel` to further implement various queue
    handlers as we will demonstrate in the default channel model.

### Event Handling in a Component

Although the number of threads that will listen to the queue is set to
one by default, it can be changed by the developer; notice that, the
order of the events per component may change if more one than one thread
is employed. If an event is inserted in the input queue of a component,
the thread of the component is automatically triggered to fetch events
from the queue on a first-come first-served basis. Events are defined
with a basic data structure shown in
Listing [\[code:Event\]](#code:Event){reference-type="ref"
reference="code:Event"}.

``` {#code:Event .python language="Python" caption="Event class." label="code:Event"}
class Event:
  def __init__(self, eventsource, event, eventcontent):
    self.eventsource = eventsource
    self.event = event
    self.time = datetime.datetime.now()
    self.eventcontent = eventcontent
```

An event is generated by a component that becomes the source of that
event. The component reference is stored in the `eventsource` member of
the `Event` class. The `event` member defines the event. Each component
has to declare its own `ComponentEventTypes` enumeration if events
beyond the defaults will be used. For example, the default channel model
uses INCH and DLVR events that are defined in `ChannelEventTypes` class.

Eventhandlers keeps the association between the event and its handler
function. The `eventhandlers` has to be populated with
component-specific events on initialization of the component instance.
Using the `eventhandler` dictionary, the `queuehandler` determines the
member function which is going to be invoked by the thread that runs the
component. Note that, events are enumerations. We will elaborate more on
event handling in the subsequent sections. Event creation time is stored
in the *time* member. The content that will be carried from one
component to another inside the event is the `eventcontent` member.
Event contents are, in general, the messages the peering components
exchange although any content is allowed in the implementation.

``` {#code:ComponentModelQueueHandler .python language="Python" caption="ComponentModel class: queuehandler and triggerevent" label="code:ComponentModelQueueHandler"}
class ComponentModel:
  ...   
  def queuehandler(self, myqueue):
    while True:
      workitem = myqueue.get()
      if workitem.event in self.eventhandlers:  # call the handler
        self.eventhandlers[workitem.event](eventobj=workitem) 
      myqueue.task_done()

  def triggerevent(self, eventobj: Event):
    self.inputqueue.put_nowait(eventobj)
```

The `queuehandler` is a simple function as shown in
Listing [\[code:ComponentModelQueueHandler\]](#code:ComponentModelQueueHandler){reference-type="ref"
reference="code:ComponentModelQueueHandler"}. It fetches the event ahead
of the queue that is passed as a parameter to itself, gets the event
name from the event object, associates the event with the event handler
by a lookup in the `eventhandlers` dictionary and then calls the event
handler by passing the event as the parameter. The `triggerevent`
function is used by components to put events into the input queue of a
component. For any event ***evt***, the handler is the function `onEvt`
where the \"`eventobj`\" of class `Event` is the sole parameter.

## Composition of Components

Components are stacked to construct a complex component. Since we follow
a **stack** hierarchy, every component will have a reference to zero or
more component on top or bottom of itself. Component can be connected to
other components at the same layer as peers. The references to other
components are called as connectors. Components send each other events
through connectors. There is a many-to-many relationship among
components. A component has three connectors by default: \"UP\",
\"DOWN\" and \"PEER\". The \"UP\" and \"DOWN\" connectors refers to the
component that resides at the immediate higher or immediate lower
layers, respectively. The \"PEER\" connector is used to communicate to
other component at the same layer. Any complex component can be
implemented out of simpler components by following this composition
mechanism without any limitation on the depth.

``` {#code:ComponentModelComposition .python language="Python" caption="ComponentModel class: composition functions" label="code:ComponentModelComposition"}
class ConnectorTypes(Enum):
  DOWN = "DOWN"
  UP = "UP"
  PEER = "PEER"

class ComponentModel:
  ...   
  def connectMeToComponent(self, name, component):
    try:
      self.connectors[name] = component
    except AttributeError:
      self.connectors = ConnectorList()
      self.connectors[name] = component

  def connectMeToChannel(self, name, channel):
    try:
      self.connectors[name] = channel
    except AttributeError:
      self.connectors = ConnectorList()
      self.connectors[name] = channel
    connectornameforchannel = self.componentname + str(self.componentinstancenumber)
    channel.connectMeToComponent(connectornameforchannel, self)
```

As can be seen in
Listing [\[code:ComponentModelComposition\]](#code:ComponentModelComposition){reference-type="ref"
reference="code:ComponentModelComposition"}, components are linked to
each other following the stack hierarchy by calling the
`connectMeToComponent` function that takes two input parameters: the
first parameter indicates the name of the connector type (\"UP\",
\"DOWN\" or \"PEER\") and the second one is the reference to the
to-be-linked components. A developer may give connectors any name other
than those defined in the `ConnectorTypes` enumeration class and extend
the `ComponentModel` to exploit those links. An example for this way of
composition is the channel model where a channel can be connected to
more than one component to implement a broadcast channel. Towards this
aim, `connectMeToChannel` function can be used. Remember that components
in an application are to be uniquely identified with the component name
and instance number combination. Channels create connectors with this
unique identifier to refer to the components. That is,
`connectMeToChannel` function creates connectors with the unique
identifiers of components and call `connectMeToComponent` function with
that unique identifier as the name of the connector.

``` {#code:ComponentModelSend .python language="Python" caption="ComponentModel class: composition functions" label="code:ComponentModelSend"}
class ComponentModel:
  ...   
  def senddown(self, event: Event):
    try:
      for p in self.connectors[ConnectorTypes.DOWN]:
        p.triggerevent(event)
    except:
      pass

  def sendup(self, event: Event):
    try:
      for p in self.connectors[ConnectorTypes.UP]:
        p.triggerevent(event)
    except:
      pass

  def sendpeer(self, event: Event):
    try:
      for p in self.connectors[ConnectorTypes.PEER]:
        p.triggerevent(event)
    except:
      pass
```

Components invoke each other using `sendup`, `senddown` and `sendpeer`
functions shown in
Listing [\[code:ComponentModelSend\]](#code:ComponentModelSend){reference-type="ref"
reference="code:ComponentModelSend"}. When these functions are called,
all of the components associated with the designated connector receives
the event. If the component does not implement the associated event
handler with the event, then the event is silently discarded for that
component. Multiplexing is not employed; components are supposed to take
actions by implementing the designated event or by implementing the
multiplexing feature by some field defined in the `eventcontent` field.

### An Example Composition

An example composition of four components is shown in
Figure [\[fig:compositionexample\]](#fig:compositionexample){reference-type="ref"
reference="fig:compositionexample"}. In this stack, there are three
layers. At the top, there is only one component, A. In the interim
layer, there are two components, B and N. At the bottom, we see only the
C component. A's \"DOWN\" port is connected to both B and N. C's \"UP\"
port is connected to both B and N. B and N are connected to each other
through the \"PEER\" port.

Listing [\[code:compositionexample\]](#code:compositionexample){reference-type="ref"
reference="code:compositionexample"} presents the implementation of the
components of the example composition that is shown in
Figure [\[fig:compositionexample\]](#fig:compositionexample){reference-type="ref"
reference="fig:compositionexample"}. In this implementation, component A
will send down an MFRT event on handling the INIT event by `onInit`
function. In the lower layer, there are two components, namely B and N
that are connected to A. They will both receive the event and handle it.
While component B prints only information about the event on screen,
component N will further send the event down. At the bottom, component L
that is connected to N (and also to B) will receive the event generated
by N. Then, it will send the event up. Note that, this time, while
component N just prints information about the event on screen, component
B will further send the event up. Finally, component A will handle the
MFRB event generated by B. Concurrent to all this process, upon handling
the INIT event, component B sends its peers a MFRP event by using the
the `sendpeer` function. Since, N is the sole peer of B in this example,
it handles the event and prints information on screen.

``` {#code:compositionexample .python language="Python" caption="The implementation of the components of the example composition shown in Figure~\\ref{fig:compositionexample}" label="code:compositionexample"}
class A(ComponentModel):
  def onInit(self, eventobj: Event):
    if self.componentinstancenumber == 0:
      evt = Event(self, EventTypes.MFRT, "A to lower layer")
      self.senddown(evt)

  def onMessageFromBottom(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}\n")

class B(ComponentModel):
  def onInit(self, eventobj: Event):
    evt = Event(self, EventTypes.MFRP, "B to peers")
    self.sendpeer(evt)

  def onMessageFromTop(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}\n")

  def onMessageFromBottom(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}\n")
    evt = Event(self, EventTypes.MFRB, "B to higher layer")
    self.sendup(evt)

  def onMessageFromPeer(self, eventobj: Event):
    print(f"I am {self.componentname}, got message from peer, eventcontent={eventobj.eventcontent}\n")

class N(ComponentModel):
  def onMessageFromTop(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}\n")
    evt = Event(self, EventTypes.MFRT, "N to lower layer")
    self.senddown(evt)

  def onMessageFromBottom(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}\n")

  def onMessageFromPeer(self, eventobj: Event):
    print(f"I am {self.componentname}, got message from peer, eventcontent={eventobj.eventcontent}\n")

class L(ComponentModel):
  def onMessageFromTop(self, eventobj: Event):
    print(f"I am {self.componentname}, eventcontent={eventobj.eventcontent}")
    evt = Event(self, EventTypes.MFRB, "L to higher layer")
    self.sendup(evt)
```

All these simple components A, B, N and L are connected to each other to
form a single, more complex component that we refer to as the *Node*
component. The *Node* component is shown in
Listing [\[code:compositionexamplenode\]](#code:compositionexamplenode){reference-type="ref"
reference="code:compositionexamplenode"}. Note that, the *Node*
component extends the *ComponentModel* class similar to the other simple
components. That is, it is a single-threaded automaton that can handle
the default events (INIT, MFRB, MFRT, MFRP) among other
implementation-specific events. The *Node* component overwrites the
constructor to instantiate the simple components and connect them to
each other following the stack hierarchy. As an important remark, any
complex component that overwrites the constructor, finally, has to call
the constructor of the `super`. The constructor of the *Node* calls the
*connectMeToComponent* function to link components to higher layer,
lower layer or the same layer (peer) components. The highest layer
component does not have an \"UP\" connector. The lowest-layer
component's DOWN connector has to be associated to the *Node*. Node's UP
connector is linked to the lowest-layer component(s) in the hierarchy.

``` {#code:compositionexamplenode .python language="Python" caption="The implementation of the node model of the example composition shown in Figure~\\ref{fig:compositionexample}" label="code:compositionexamplenode"}
class Node(ComponentModel):
   def onMessageFromTop(self, eventobj: Event):
    self.senddown(Event(self, EventTypes.MFRT, eventobj.eventcontent))

  def onMessageFromBottom(self, eventobj: Event):
    self.sendup(Event(self, EventTypes.MFRB, eventobj.eventcontent))

  def __init__(self, componentname, componentid):
    # SUBCOMPONENTS
    self.A = A("A", componentid)
    self.N = N("N", componentid)
    self.B = B("B", componentid)
    self.L = L("L", componentid)

    # CONNECTIONS AMONG SUBCOMPONENTS
    self.A.connectMeToComponent(ConnectorTypes.DOWN, self.B)
    self.A.connectMeToComponent(ConnectorTypes.DOWN, self.N)

    self.N.connectMeToComponent(ConnectorTypes.UP, self.A)
    self.B.connectMeToComponent(ConnectorTypes.UP, self.A)

    self.N.connectMeToComponent(ConnectorTypes.PEER, self.B)
    self.B.connectMeToComponent(ConnectorTypes.PEER, self.N)

    self.B.connectMeToComponent(ConnectorTypes.DOWN, self.L)
    self.N.connectMeToComponent(ConnectorTypes.DOWN, self.L)

    self.L.connectMeToComponent(ConnectorTypes.UP, self.B)
    self.L.connectMeToComponent(ConnectorTypes.UP, self.N)

    # Connect the bottom component to the composite component....
    self.L.connectMeToComponent(ConnectorTypes.DOWN, self)
    self.connectMeToComponent(ConnectorTypes.UP, self.L)

    \texttt{super}().__init__(componentname, componentid)
```

The main function of the experiment creates a topology and starts the
experiment as presented in
Listing [\[code:compositionexamplemain\]](#code:compositionexamplemain){reference-type="ref"
reference="code:compositionexamplemain"}. The INIT events are generated
for all components when the `start` function of the topology is called.
We will examine the `Topology` singleton class in the next section. Note
that, every experiment has to generate a topology and call the `start`
function.

``` {#code:compositionexamplemain .python language="Python" caption="The main function of the example composition shown in Figure~\\ref{fig:compositionexample}" label="code:compositionexamplemain"}
def Main():
  topo = Topology();
  topo.constructSingleNode(Node, 0)
  topo.start()
  while (True): pass

if __name__ == "__main__":
  Main()
```

``` {#code:compositionoutput .python language="Python" caption="The output of the example composition" label="code:compositionoutput"}
I am B, eventcontent=A to lower layer
I am N, got message from peer, eventcontent=B to peers
I am N, eventcontent=A to lower layer
I am L, eventcontent=N to lower layer
I am N, eventcontent=L to higher layer
I am B, eventcontent=L to higher layer
I am A, eventcontent=B to higher layer
```

## Topology

The topology of the to-be-experimented ad hoc network is generated using
the `Networkx` Python package. In an experimentation model, there will
be ad hoc nodes that are connected to each other over some channels. The
DOWN connector of nodes are linked to the channels. Channels do not
employ the default connector types. The unique identifier (name
concatenated with the instance number) are employed as connector names
in channels. The main function of the

``` {#code:topologyclass .python language="Python" caption="The Topology class" label="code:topologyclass"}
@singleton
class Topology():
  nodes = {}
  channels = {}

  def constructFromGraph(self, G: nx.Graph, nodetype, channeltype):
    self.G = G
    nodes = list(G.nodes)
    edges = list(G.edges)
    for i in nodes:
      cc = nodetype(nodetype.__name__, i)
      self.nodes[i] = cc
    for k in edges:
      ch = channeltype(channeltype.__name__, str(k[0]) + "-" + str(k[1]))
      self.channels[k] = ch
      self.nodes[k[0]].connectMeToChannel(ConnectorTypes.DOWN, ch)
      self.nodes[k[1]].connectMeToChannel(ConnectorTypes.DOWN, ch)

  def constructSingleNode(self, nodetype, instancenumber):
    ...
    
  def constructSenderReceiver(self, sendertype, receivertype, channeltype):
    ...
```

A topology may consist of one or more nodes (or components). In the
example we described above, we created a single-node topology without
any channels by calling the `constructSingleNode` function of the
`Topology` class. To invoke the INIT event for all instantiated
components, the `start` function of the `Topology` class has to be
invoked. Then, the main thread has to loop forever as shown in
Listing [\[code:compositionexamplemain\]](#code:compositionexamplemain){reference-type="ref"
reference="code:compositionexamplemain"}.

There are several ways for creating a topology as shown in
Listing [\[code:topologyclass\]](#code:topologyclass){reference-type="ref"
reference="code:topologyclass"}. In general, `networkX` graph generation
methods are used to create a graph that will be provided as an input
parameter to the `constructFromGraph` function of the `Topology` class.
This is a very powerful method since `networkX` package handles many
graph generators. For each node, components of type `nodetype` are
created and for each edge in the graph, a channel of type `channeltype`
is created and the components are connected to that channel.

## Registry

While the `Topology` class manages the nodes and their interconnections,
the `Registry` shown in
Listing [\[code:ComponentRegistry\]](#code:ComponentRegistry){reference-type="ref"
reference="code:ComponentRegistry"} keeps track of all components in the
experiment. The registry is a singleton and can be accessed from any
component in the experiment. You can query the registry by unique
idenfiers (name and instance number of a component) or by the reference
to the component. The registry simply keeps a dictionary of the
components where the key is the unique identifiers of the components.
The `start` function of the `Topology` calls the `init` function of the
registry which individually puts the INIT event in the input queue of
all components.

``` {#code:ComponentRegistry .python language="Python" caption="The ComponentRegistry class" label="code:ComponentRegistry"}
@singleton
class ComponentRegistry():
  components = {}
  def getComponentByInstance(self, instance):
    listOfKeys = list()
    listOfItems = self.components.items()
    for item in listOfItems:
      if item[1] == instance:
        listOfKeys.append(item[0])
    return listOfKeys

  def addComponent(self, component):
    key = component.componentname + str(component.componentinstancenumber)
    self.components[key] = component

  def getComponentByKey(self, componentname, componentinstancenumber):
    key = componentname + str(componentinstancenumber)
    return self.components[key]

  def init(self):
    for itemkey in self.components:
      cmp = self.components[itemkey]
      cmp.inputqueue.put_nowait(Event(self, EventTypes.INIT, None))
```

## Messages and Encapsulation

``` {#code:messages .python language="Python" caption="How to handle messages and encapsulation" label="code:messages"}
class GenericMessagePayload():
  def __init__(self, messagepayload):
    self.messagepayload = messagepayload

class GenericMessageHeader():
  def __init__(self, messagetype, messagefrom, messageto, nexthop=float('inf'), sequencenumber=-1):
    self.messagetype = messagetype
    self.messagefrom = messagefrom
    self.messageto = messageto
    self.nexthop = nexthop
    self.sequencenumber = sequencenumber
    
class GenericMessage:
  def __init__(self, header, payload):
    self.header = header
    self.payload = payload
    self.uniqueid = str(header.messagefrom) + "-" + str(header.sequencenumber)
```

The `eventcontent` field of the `Event` class is a generic member.
Anything can be provided as event content. However, in this book, we
assume the ad hoc network model that will be experimented is a packet
switching network where store-and-forward mechanism is employed.
Although the typical approach of implementing separate physical
addresses at the link layer and network-specific addresses at the
network layer can be implemented over this design, we will generally use
the `componentinstancenumber` as the unique address of a node. Inside a
node, if a developer requires unique addressing of components, the
unique identifier of components, that is component name and number
together, can be used.

The generic message structure is a simple one as shown in
Listing [\[code:messages\]](#code:messages){reference-type="ref"
reference="code:messages"}. Messages have headers following the
`GenericMessageHeader` class and payloads following the
`GenericMessagePayload` class. Messages can be encapsulated using this
structure. Messages can be multiplexed and demultiplexed using the
`messagetype` field. In other words, create a message, put the other
message in the payload and tag this message with another type. This
structure allows us to design generic networking stacks. The other
fields of the header are self descriptive.

Any extended component can also extend the `GenericMessage*` to
construct its own message structure.

## Channel Model

The `Channel` class, which is shown in
Listing [\[code:Channel\]](#code:Channel){reference-type="ref"
reference="code:Channel"}, is an extension of the `ComponentMode` class.
In other words, a channel is also a component that is significantly
overwritten. The generic channel model has two additional event types:
INCH and DLVR. As an extension of the component model, the constructor
first calls the constructor of the `super`. Then, it adds the
channel-specific event handlers. The channel model adds two additional
queues to the input queue, namely they are the channel and the output
queues.

Channels have three pipeline stages. The MFRT event handler is the first
pipeline stage. The INCH event handler is the interim pipeline stage and
the DLVR event handler is the final (output) pipeline stage. All
pipeline stages have separate queues with separate threads; a typical
channel has three threads. Messages that are transmitted over channels
can be, among others, dropped, replicated, modified, or delayed. Such
phenomena can be incorporated into extended channel models using these
three pipeline stages. A developer may revolve an event over the same
pipeline stage a number of times if required. The default DLVR event
handler, delivers the event that carries a message to all of the
components that are connected to the channel. In short, the default
channel model is a broadcast channel with no losses or duplicated.

``` {#code:Channel .python language="Python" caption="The Channel class" label="code:Channel"}
class ChannelEventTypes(Enum):
  INCH = "processinchannel"
  DLVR = "delivertocomponent"

class Channel(ComponentModel):
  def onInit(self, eventobj: Event):
    pass

  # Overwrite onSendToChannel if you want to do something in the first pipeline stage
  def onMessageFromTop(self, eventobj: Event):
    # channel receives the input message and will process the message by the process event in the next pipeline stage
    myevent = Event(eventobj.eventsource, ChannelEventTypes.INCH, eventobj.eventcontent)
    self.channelqueue.put_nowait(myevent)

  # Overwrite onProcessInChannel if you want to do something in interim pipeline stage
  def onProcessInChannel(self, eventobj: Event):
    # Add delay, drop, change order whatever....
    # Finally put the message in outputqueue with event deliver
    myevent = Event(eventobj.eventsource, ChannelEventTypes.DLVR, eventobj.eventcontent)
    self.outputqueue.put_nowait(myevent)

  # Overwrite onDeliverToComponent if you want to do something in the last pipeline stage
  # onDeliver will deliver the message from the channel to the receiver component using messagefromchannel event
  def onDeliverToComponent(self, eventobj: Event):
    callername = eventobj.eventsource.componentinstancenumber
    for item in self.connectors:
      callees = self.connectors[item]
      for callee in callees:
        calleename = callee.componentinstancenumber
        # print(f"I am connected to {calleename}. Will check if I have to distribute it to {item}")
        if calleename == callername:
          pass
        else:
          myevent = Event(eventobj.eventsource, EventTypes.MFRB, eventobj.eventcontent)
          callee.triggerevent(myevent)

  def __init__(self, componentname, componentinstancenumber):
    \texttt{super}().__init__(componentname, componentinstancenumber)
    self.outputqueue = queue.Queue()
    self.channelqueue = queue.Queue()
    self.eventhandlers[ChannelEventTypes.INCH] = self.onProcessInChannel
    self.eventhandlers[ChannelEventTypes.DLVR] = self.onDeliverToComponent

    for i in range(self.num_worker_threads):
      # note that the input queue is handled by the super class...
      t = Thread(target=self.queuehandler, args=[self.channelqueue])
      t1 = Thread(target=self.queuehandler, args=[self.outputqueue])
      t.daemon = True
      t1.daemon = True
      t.start()
      t1.start()
```

Although, the order of the messages generated by the same component can
be preserved, the order of messages generated by different components
may change since the pipeline stages are handled by separate threads
that depend on the process scheduling of the employed operating system.

As the channel specific event handlers propagate the event to the
subsequent pipeline stage, they keep the `eventsource` intact. We do not
let channels put their references as the `eventsource`, to make channels
transparent to the components. A developer has to employ the same
approach when the channel models are extended. Furthermore, the
`triggerevent` function puts the events into the input queue by default.
Since channels have multiple queues, we do not invoke the `triggerevent`
function. The events are inserted to the queues directly.

As we have already described, the lowest-layer component's DOWN
connector is connected to the the node model and the DOWN connector of
the node model is connected to a channel. In the reverse direction, the
channels have separate connector types for all components that are
connected to itself and those connectors are references with the unique
identifier of the connected component.

The `connectMeToComponent` (or `connectMeToChannel`) function of the
`ComponentModel` can be extended to implement various channel models.
For instance, in a point-to-point (P2P) first-in-first-out (FIFO)
channel model, the number of connected components to a channel can be
limited to at most two by overwriting the `connectMeToComponent`
function.
