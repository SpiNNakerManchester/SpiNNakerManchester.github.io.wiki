This page describes the information required to be able to inject data into SpiNNaker machines.

## Page Contents
* [Disclaimer](#disclaimer)
* [EIEIO messages](#eieio)
* [ReverseIPTagableVertex](#reverse)
* [Example](#example)



## <a name="disclaimer"></a> Disclaimer

The first thing that you should be aware of is that packet injection during runtime is not what we call standard PyNN functionality. Therefore the spiNNaker tool chain splits standard PyNN functionality (sPyNNaker front end module) with none standard PyNN functionality (sPyNNakerWithExternalDevices, sPyNNakerRecurrentSTDPPlugin). 

All of the support for data injection into SpiNNaker exist inside the sPNNakerWithExternalDevices module. 
The model required to support data injection into a SpiNNaker machine is called the ReverseIPTagableVertex which source code can be found at [sPNNakerWithExternalDevices/spynnaker_external_devices_plugin/control_models/reverse_ip_tag_mulit_cast_source.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/spynnaker_external_devices_plugin/pyNN/control_models/reverse_ip_tag_multi_cast_source.py).

The rest of this page walks through how to use the reverse_ip_tag_mulit_cast_source model via two examples stored inside the [sPNNakerWithExternalDevices/examples/](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/tree/master/examples) folder.

## <a name="eieio"></a> EIEIO Messages
All interfaces into and out of a SpiNNaker machine are encapsulated within a External-Internal-Event-Input-Output (EIEIO) protocol format. A more clear definition of EIEIO protocol can be found at: [EIEIO Protocol](https://github.com/SpiNNakerManchester/SpiNNakerManchester.github.io/wiki/External-Internal-Event-Input-Output-%28EIEIO%29-Protocol). 

This means that the reverse_ip_tag_mulit_cast_source model expects packets being sent to it to be in a EIEIOmessage format.


## <a name="example"></a> Example Usage

If you go to [sPNNakerWithExternalDevices/examples/spike_injection.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/spike_injection.py) you will find a synfire chain which is stimulated by spike source external to the SpiNNaker machine. The [sPNNakerWithExternalDevices/examples/host_based_injector_tester.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/host_based_injector_tester.py) which sends a collection of messages EIEIO which covers the entire combination of EIEIO headers. 

**NOTE**: It is worth noting that no sPynnaker models handles MC packets with payloads, so it is recommended to not send packet with payloads unless you have some proxy model to handle the transition between MC with payload into a MC packet for transmissions.

### Spike Injected Synfire chain

If you look at the [spike_injection](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/spike_injection.py) example code on line 39-42 you will see an instantiation of a _ReverseIpTagMultiCastSource_ model which is inheirtted from the [sPyNNakerExternalDevicesPlugin](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin) module (referred to by the **_externaldevices_**). 

`populations.append(
    frontend.Population(nNeurons, externaldevices.ReverseIpTagMultiCastSource,
                        cell_params_spike_injector_with_prefix,
                        label='spike_injector_1'))`

Lines 20 to 30 show two different sets of parameters used to configure the _ReverseIpTagMultiCastSource_. Lines 20 to 25 define a _ReverseIpTagMultiCastSource_ which does not contain a prefix, and therefore EIEIO packets being transmitted to the SpiNNaker machine on port 12345 will require to contain a 32 bit key.

`cell_params_spike_injector = {'host_port_number' : 12345,
                              'host_ip_address'  : "localhost",
                              'virtual_key'      : 458752,
                              'prefix'           : None,
                              'tag'              : None}`

Lines 26 to 30 shows a set of paramters for configuring the _ReverseIpTagMultiCastSource_ which does contain a prefix to added to top 16 bits of any key (in this case, the value **7**) contained within a recieved EIEIO message. Yet again, this model is configured to receive EIEIO packets sent to the SpiNNaker machine on port 12345.

`cell_params_spike_injector_with_prefix = {'host_port_number' : 12345,
                                          'host_ip_address'  : "localhost",
                                          'virtual_key'      : 458752,
                                          'prefix'           : 7,
                                          'tag'              : None}`

### Packet Injector

If you now look at the [host_based_injector_tester.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/host_based_injector_tester.py) you will see a seqeunce of EIEIO messages being created and transmitted to a SpiNNaker machine. If you look at line 8, you will find a **ReverseIPTagConnection** (imported on line 5) which has been instantiated to connect to the SpiNNaker board on hostname **spinn-9.cs.man.ac.uk** on the same port number (12345) as defined in the spike_injection's **ReverseIpTagMultiCastSource** port. The reason for a **ReverseIPTagConnection** is to reflect that your communicating with a **ReverseIpTagMultiCastSource** model and to date this is the only connection whcih supports sending EIEIO messages.

**NOTE: Before running this example, please change the parameter _remote_host_ to point to your own board.**

`from spinnman.connections.udp_packet_connections.reverse_iptag_connection import ReverseIPTagConnection
...
udp_connection = ReverseIPTagConnection(remote_host="spinn-9.cs.man.ac.uk",
                                        remote_port=12345)`

As this example is in python, you can import the data structures used by [spinnman](https://github.com/SpiNNakerManchester/SpiNNMan) to handle EIEIO Messages (as seen on lines 1 to 4) which consist of a [EIEIOHeader](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_header.py), [EIEIOMessage](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_message.py), [EIEIOCommandMesage](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_command_message.py), [EIEIOCommandHeader](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_command_header.py), [EIEIOTypeParam](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_prefix_type.py), and a [EIEIO_prefix_type](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_prefix_type.py)). A EIEIO message contains a EIEIO header object as well as a byte_array for data. 
`from spinnman.messages.eieio.eieio_header import EIEIOHeader
from spinnman.messages.eieio.eieio_message import EIEIOMessage
from spinnman.messages.eieio.eieio_type_param import EIEIOTypeParam
from spinnman.messages.eieio.eieio_prefix_type import EIEIOPrefixType`

**NOTE**: There is no need to instantiate the data part of the EIEIOMessage but we do so here for completeness. 

For a EIEIO Header there are a set of 7 parameters as shown below:

`class EIEIOHeader(object):

    def __init__(self, type_param, count_param, tag_param=0, prefix_param=None,
                 payload_base=None, prefix_type=None, is_time=False):` 

* **type_param**: The type of message format to be used in the EIEIO Message. This consists of a Enum defined by the [EIEIOTypeParam](https://github.com/SpiNNakerManchester/SpiNNMan/blob/master/spinnman/messages/eieio/eieio_prefix_type.py) Enum which contains either:
1. 16 bit keys
1. 16 bit keys and 16 bit payloads
1. 32 bit keys
1. 32 bit keys and 32 bit payloads

**NOTE**: there is no support for a mixture of different sized keys and payload within the same EIEIO message.

* **count_param**: The number of keys or key-payload combos that this EIEIO message will contain.
* **tag_param**: The tag param from the [EIEIO packet Format definition](https://github.com/SpiNNakerManchester/SpiNNakerManchester.github.io/wiki/External-Internal-Event-Input-Output-%28EIEIO%29-Protocol).
* **prefix_param**: The prefix to be or-ed to any key which does not have a prefix and is 16 bit in size.
* **payload_base**: The payload to be or-ed to any payload.
* **prefix_type**: A second Enum which deduces if the prefix is to be applied to the lwoer or high 1/2 of the 32 bit key to be trnasmitted into the SpiNNaker communciation fabric. 
* **is_time**: This is a boolean which deduces that the payload base is really a time stamp and therefore should not be or-ed with any payloads. 

On lines 16, 22, 29, 35 etc you will see a 










## <a name="reverse"></a> ReverseIPTagableVertex

The reverseIPTagableVertex works by using a new piece of functionality supported by sark called a ReverseIptag. A reverseIPTag is a IPTAG which states that any packet coming from a given port should be sent to a given destination processor on the machine. 

If we look at the parameters from reverseIPTagableVertex vertex:

`class ReverseIpTagMultiCastSource(AbstractPartitionableVertex,`
                                  `AbstractDataSpecableVertex,`
                                  `AbstractReverseIPTagableVertex):`
`....`
    `#constructor`
    `def __init__(self, n_neurons, host_port_number, host_ip_address, 
                 virtual_key, label, machine_time_step, 
                 timescale_factor=None, tag=None, check_key=True, 
                 prefix=None, key_left_shift=0):`

There are 11 parameters here where many of them are set to default values. 
**NOTE**: If the end user is initialising this model via a PyNN population, then parameters 6 and 10 are included automatically via the [PyNN population](https://github.com/SpiNNakerManchester/sPyNNaker/blob/workshop_jan_2015_code-freeze/spynnaker/pyNN/models/pynn_population.py) initialisation code on lines 73 and 74. 

* **n_neurons**: The number of _n_neurons_ that are encapsulated within this model. We'd recommend that for a basic ReverseIpTagMultiCastSource there should only be 1 neuron.

* **Host_port_number**: The _port number_ which packets are going to be sent to from the external data generator. An example of this would be a spike generator that exists on the host and injects spikes to the SpiNNaker machine on port 19876.

* **host_ip_address**: The _hostname_ which packets are going to be sent to from the external data generator. An example of this would be a spike generator that exists on the host and injects spikes to the SpiNNaker machine on the Ethernet connection with IP address 192.168.182.2. Both the **Host_port_number** and **host_ip_address** result in a definition of a socket.

* **virtual_key**: The key that the ReverseIpTagMultiCastSource is going to use when transmitting the MC packets. This is required to be a single key, as the current tool chain does not support multiple key sets. The reason you need to define a key is that the MC packets are routed via routing entries within the SpiNNaker machine, therefore the tool chain needs to know what key your going to transmit with so that it can set up routers correctly.

* **label**: The string definition of the population. This is just a user readable id which is used in reports.

* **machine_time_step**: This is the execution time in ms which a timer tic is expected to execute in. This works in collaberation with the **time_scale_factor** which slows the system down even further. This is required to support the model knowing when to finish running.

* **timescale_factor**: This is the second parameter to control how quickly the model exeuctes on the machine, this is a multiplication factor to the **machine_time_step**. This means that a **machine_time_step** of 1000 (1ms) and a **timescale_factor** of 10 would result in a timer tic interupt being set off every 10 milliseconds. Even though the timer tic interupt is being set off every 10 milliseconds, the model code still operates as if it was running at 1ms time steps.

* **tag**: This is the _tag_ id used by the IPTAG system used by SpiNNaker to control where packets going in and out of SpiNNaker go in relation to sockets and processors.

**NOTE:** Parameters 9 to 11 are all to program the model for the type of EIEIO messages it should expect to receive.

* **check_key**: This is a boolean value which if set makes the c code check that the key being transmitted by the EIEIO message packet is valid for the routing entry it was set up for. If the key does not meet the correct key, the packet is not sent to the router to travel through the communciation fabric. This is because it is unlikely to have a routing entry and therefore will be snet to the local monitor core and dropped. 

* **prefix**: This a 32 bit number which is used if the EIEIO packet being injected into SpiNNaker contains 16 bit keys. This is because keys within SpiNNaker are 32 bit numbers and therefore a 16 bit key is ambiguous in how to represent it within the routing system of SpiNNaker. If the EIEIO packet does include 16 bit keys, this prefix is or-ed with the key which has been left shifted by **key_left_shift** dedetermined in parameter 11. 

* **key_left_shift**: This is a integer value between 0 and 11 which deduces how much to shift the key when or-ing the default prefix specificed by the **prefix** parameter.  



