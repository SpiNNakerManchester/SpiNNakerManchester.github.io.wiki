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

If you go to [sPNNakerWithExternalDevices/examples/spike_injection.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/spike_injection.py) you will find a synfire chain which is stimulated by spike source external to the SpiNNaker machine. The [sPNNakerWithExternalDevices/examples/host_based_injector_tester.py](https://github.com/SpiNNakerManchester/sPyNNakerExternalDevicesPlugin/blob/master/examples/host_based_injector_tester.py) which sends a collection of messages EIEIO which covers the entire combination of EIEIO headers. It is worth noting that no sPynnaker models handles MC packets with payloads, so it is recommended to not send packet with payloads unless you have some proxy model to handle the transition between MC with payload into a MC packet for transmissions.



## <a name="reverse"></a> ReverseIPTagableVertex

The reverseIPTagableVertex works by using a new piece of functionality supported by sark called a ReverseIptag. A reverseIPTag is a IPTAG which states that any packet coming from a given port should be sent to a given destination processor on the machine. 

If we look at the parameters from reverseIPTagableVertex vertex:

`class ReverseIpTagMultiCastSource(AbstractPartitionableVertex,`
                                  `AbstractDataSpecableVertex,`
                                  `AbstractReverseIPTagableVertex):`
`....`
    `#constructor`
    `def __init__(self, n_neurons, host_port_number, host_ip_address, 
                 virtual_key, label, machine_time_step, tag=None, 
                 check_key=True, prefix=None, timescale_factor=None,
                 key_left_shift=0):`

There are 11 parameters here where many of them are set to default values. 

1. **n_neurons**: The number of n_neurons that are encapsulated within this model. We'd recommend that for a basic ReverseIpTagMultiCastSource there should only be 1 neuron.

2. **Host_port_number**: The port number which packets are going to be sent to from the external data generator. An example of this would be a spike generator that exists on the host and injects spikes to the SpiNNaker machine on port 19876.

3. **host_ip_address**: the hostname which packets are going to be sent to from the external data generator. An example of this would be a spike generator that exists on the host and injects spikes to the SpiNNaker machine on the Ethernet connection with IP address 192.168.182.2. Both 2 and 3 result in a definition of a socket.

4. **virtual_key**: the key that the ReverseIpTagMultiCastSource is going to use when transmitting the MC packets. This is required to be a single key, as the current tool chain does not support multiple key sets. The reason you need to define a key is that the MC packets are routed via routing entries within the SpiNNaker machine, therefore the tool chain needs to know what key your going to transmit with so that it can set up routers correctly.

5. **label**: the string definition of the population. This is just a user readable id which is used in reports.

6. **machine_time_step**: this is the time step of the machine. This is required to support the model knowing when to finish running.

parameters 7 to 11 are all to program the model for the type of EIEIO messages it should expect to receive.

7. **tag**: this is the tag id used by the IPTAG system used by SpiNNaker to control where packets going in and out of SpiNNaker go in relation to sockets and processors.

8. **check_key**: this is a boolean value which if set makes the c code check that the key being transmitted by the EIEIO message packet is valid for the routing entry it was set up for. If the key does not meet the correct key, the packet is not sent to the router to travel through the communciation fabric. This is because it is unlikely to have a routing entry and therefore will be snet to the local monitor core and dropped. 

9. **prefix**: 

10. **timescale_factor**: 

11. key_left_shift: 



