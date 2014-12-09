This page describes the information required to be able to inject data into SpiNNaker machines.

## Page Contents
* [Disclaimer](#disclaimer)
* [EIEIO messages](#eieio)
* [ReverseIPTagableVertex](#reverse)


## <a name="disclaimer"></a> Disclaimer

The first thing that you should be aware of is that packet injection during runtime is not what we call standard PyNN functionality. Therefore the spiNNaker tool chain splits standard PyNN functionality (sPyNNaker front end module) with none standard PyNN functionality (sPyNNakerWithExternalDevices, sPyNNakerRecurrentSTDPPlugin). 

All of the support for data injection into SpiNNaker exist inside the sPNNakerWithExternalDevices module. 
The model required to support data injection into a SpiNNaker machine is called the ReverseIPTagableVertex which source code can be found at sPNNakerWithExternalDevices/spynnaker_external_devices_plugin/control_models/reverse_ip_tag_mulit_cast_source.py

The rest of this page walks through how to use the reverse_ip_tag_mulit_cast_source model via two examples stored inside the sPNNakerWithExternalDevices/examples/ folder.

## <a name="eieio"><\a> EIEIO Messages
All interfaces into and out of a SpiNNaker machine are encapsulated within a External-Internal-Event-Input-Output (EIEIO) protocol format. A more clear definition of EIEIO protocol can be found at: [link](https://github.com/SpiNNakerManchester/SpiNNakerManchester.github.io/wiki/External-Internal-Event-Input-Output-%28EIEIO%29-Protocol). 

This means that the reverse_ip_tag_mulit_cast_source model expects packets being sent to it to be in a EIEIOmessage format.

## <a name="reverse"><\a> ReverseIPTagableVertex

The reverseIPTagableVertex works by using a new piece of functionality supported by sark called a ReverseIptag. A reverseIPTag is a IPTAG which states that any packet coming from a given port should be sent to a given destination processor on the machine. 

If we look at the parameters from reverseIPTagableVertex vertex:

`class ReverseIpTagMultiCastSource(AbstractPartitionableVertex,`
                                  `AbstractDataSpecableVertex,`
                                  `AbstractReverseIPTagableVertex):`
`....`
    `#constructor`
    `def __init__(self, n_neurons, host_port_number, host_ip_address,`
                 `virtual_key, label, machine_time_step, check_key=True,`
                 `prefix=None, prefix_type=None, tag=None, key_left_shift=0):`

There are 11 parameters 