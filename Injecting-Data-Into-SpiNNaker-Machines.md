This page describes the information required to be able to inject data into SpiNNaker machines.

Page Mapping
Disclaimer
ReverseIPTagableVertex
EIEIO messages


****Disclaimer****

The first thing that you should be aware of is that packet injection during runtime is not what we call standard PyNN functionality. Therefore the spiNNaker tool chain splits standard PyNN functionality (sPyNNaker front end module) with none standard PyNN functionality (sPyNNakerWithExternalDevices, sPyNNakerRecurrentSTDPPlugin). 

All of the support for data injection into SpiNNaker exist inside the sPNNakerWithExternalDevices module. 
The 

