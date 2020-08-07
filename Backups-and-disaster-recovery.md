|FIELD1|Solution specification                                                                                                               |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|-------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Delivery shall include a disaster recovery plan that outlines all steps needed to rebuild the system after total hardware failure.   |MUST    |                           |                 |
|2     |Delivery shall include a code archive and a working final disk image stored on ACMI’s SAN. ACMI's ICT team can assist in preparation of this image.|SHOULD  |                           |                 |
|3     |Delivery shall minimise dependency on hardcoded values such as MAC address or IP address.                                            |SHOULD  |                           |                 |

Our redundancy strategy is to image or clone computers using software products like Ghost, Carbon Copy Cloner and Clonezilla to create exact duplicates of hard drives to be used in event of catastrophic failure of the hardware. This allows a relatively quick means of completely rebuilding the computer to a known robust state either on the original hardware or a matching substitute. As a result downtime is minimised, as is inconvenience for our visitors.

If restoring to alternative hardware, this will occasionally fail because the software may depend on the MAC address of the network card, typically as a part of digital rights management. If this is the case then documentation of the procedure for transferring the software license to the alternative hardware is essential.
