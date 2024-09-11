## Welcome to the RadioWave Wiki!

This wiki is intended to describe and discuss software that controls a hybrid phone/radio device for amateur radio, such as the RFinder® or ComJot™ radios. It is an open-source project not affiliated with the products discussed or their respective firms. 

We named this project _RadioWave_ to distinguish it from the commercial products above and their software. 

### What problem are we trying to solve?

These and similar devices are ripe for amateur (ham) radio community experimentation. They've historically been closed-source devices that, due to the effort and expense of developing their complex software, have suffered from reliability and support issues. We believe that an open-source attempt to reimplement their software could attract community innovation, invigorate ham operators' experimental interest, and provide a mechanism for community-based support. 

So we'd like to attract two audiences: software development-minded hams who can contribute to building the software, and innovation-minded hams willing to experiment with new technology. 

### Overview of the technology

![Overview diagram](https://github.com/user-attachments/assets/978752ec-2cd6-4599-998d-ccf2126502ed)

At a high level, the above diagram represents the general class of devices under consideration. A user interacts with an Android (or similar) device, which provides the user interface (UI). This Android device communicates with and controls—often using a serial interface, possibly supplemented with GPIO control lines—a separate radio frequency (RF) module that implements the radio portion of the system. Many existing devices integrate these components into a single housing. 

### Licensing

We haven't decided on an appropriate open-source license for the project, and we welcome suggestions and comments. 

The GNU [General Public License (GPL)](https://choosealicense.com/licenses/gpl-3.0/) would be the most restrictive. While the GPL allows commercial use of the software, it also forces firms to disclose the source code for _all_ of the technology in a system that incorporates the licensed software. This potential exposure of their intellectual property (IP) makes firms less likely to use GPL-licensed software commercially. We're therefore inclined to adopt the [Lesser General Public License (LGPL)](https://choosealicense.com/licenses/lgpl-3.0/). This license allows commercial use but does not require firms to disclose their IP if they link to the licensed software through arms-length interfaces. Both GPL licenses require contributions of any improvements they make back to the community. 

### Trademarks

_RFinder_ is a registered trademark of RFinder LLC. _ComJot_ is a trademark of ComJoT LLC. 