This page describes the information required to be able to inject data into SpiNNaker machines.

## Page Mapping
### Disclaimer
### ReverseIPTagableVertex
### EIEIO messages


****Disclaimer****

The first thing that you should be aware of is that packet injection during runtime is not what we call standard PyNN functionality. Therefore the spiNNaker tool chain splits standard PyNN functionality (sPyNNaker front end module) with none standard PyNN functionality (sPyNNakerWithExternalDevices, sPyNNakerRecurrentSTDPPlugin). 

All of the support for data injection into SpiNNaker exist inside the sPNNakerWithExternalDevices module. 
The model required to support data injection into a SpiNNaker machine is called the ReverseIPTagableVertex which source code can be found at sPNNakerWithExternalDevices/spynnaker_external_devices_plugin/control_models/reverse_ip_tag_mulit_cast_source.py

The rest of this page walks through how to use the reverse_ip_tag_mulit_cast_source model via two examples stored inside the sPNNakerWithExternalDevices/examples/ folder.

****ReverseIPTagableVertex****

