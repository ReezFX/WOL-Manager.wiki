# Glossary

This page provides definitions for terms and acronyms used throughout the WOL-Manager documentation.

## Terms

| Term | Definition |
|------|------------|
| WOL | Wake-on-LAN, a networking standard that allows a computer to be turned on by a network message |
| MAC Address | Media Access Control address, a unique identifier assigned to a network interface controller (NIC) |
| Magic Packet | A special network packet that contains 16 repetitions of the target computer's MAC address, used to trigger Wake-on-LAN |
| Subnet | A logical subdivision of an IP network, allowing for more efficient network traffic management |
| CLI | Command Line Interface, a text-based interface used to operate software by typing commands |
| GUI | Graphical User Interface, a visual way of interacting with electronic devices through graphical elements |
| API | Application Programming Interface, a set of rules that allows different software applications to communicate with each other |
| Endpoint | A remote computing device that communicates with a network to which it is connected |
| TCP/IP | Transmission Control Protocol/Internet Protocol, the basic communication language or protocol of the Internet |
| UDP | User Datagram Protocol, a communications protocol used for time-sensitive transmissions such as WOL magic packets |
| Port 9 | The standard UDP port used for sending Wake-on-LAN magic packets |
| Broadcast Address | A network address used to transmit to all devices connected to a network simultaneously |
| DHCP | Dynamic Host Configuration Protocol, a network management protocol used to dynamically assign IP addresses to devices |
| Static IP | An IP address that is manually configured for a device rather than assigned by DHCP |
|
## Acronyms

| Acronym | Full Form | Description |
|---------|-----------|-------------|
| WOL | Wake-on-LAN | Technology that allows a computer to be awakened from a low-power state by a network message |
| RBAC | Role-Based Access Control | An approach to restricting system access to authorized users based on roles |
| HTTP | Hypertext Transfer Protocol | The foundation of data communication on the World Wide Web |
| HTTPS | HTTP Secure | An extension of HTTP used for secure communication over a computer network |
| REST | Representational State Transfer | An architectural style for designing networked applications |
| JSON | JavaScript Object Notation | A lightweight data-interchange format commonly used in web applications |
| SQL | Structured Query Language | A domain-specific language used for managing and querying relational databases |
| HTML | Hypertext Markup Language | The standard markup language for documents designed to be displayed in a web browser |
| CSS | Cascading Style Sheets | A style sheet language used for describing the presentation of a document written in HTML |
| JWT | JSON Web Token | A compact, URL-safe means of representing claims to be transferred between two parties |
| MFA | Multi-Factor Authentication | A security system that requires more than one method of authentication |
| SSL | Secure Sockets Layer | A standard security technology for establishing an encrypted link between a server and a client |
| TLS | Transport Layer Security | The successor to SSL, providing secure communication over a computer network |
| ORM | Object-Relational Mapping | A programming technique for converting data between incompatible type systems in relational databases and object-oriented programming |
| API | Application Programming Interface | A set of definitions and protocols for building and integrating application software |
| CRUD | Create, Read, Update, Delete | The four basic operations of persistent storage |
|
## Technical Terms

## WOL-Manager Specific Terms

| Term | Definition |
|------|------------|
| Device Group | A collection of networked devices organized together for easier management in WOL-Manager |
| Wake Schedule | A planned time for automatically waking devices using WOL-Manager |
| User Role | A set of permissions assigned to users determining their access level in WOL-Manager |
| Administrator | A user role with full access to manage all aspects of WOL-Manager |
| Standard User | A user role with limited permissions, typically only able to wake devices but not modify configuration |
| Device Status | The current state of a managed device (online, offline, unknown) in WOL-Manager |
| Network Scan | The process of discovering devices on a network for potential management by WOL-Manager |
| Broadcast Domain | A logical division of a computer network where all nodes can reach each other by broadcast at the data link layer |
| WOL-enabled NIC | A Network Interface Card that supports Wake-on-LAN functionality |
| WOL-Manager Dashboard | The main interface showing device status and providing wake functionality |
| Wake Action | The process of sending a magic packet to wake a remote device |
| Device Management | The WOL-Manager module for adding, editing, and removing devices |
| Logging Level | The detail level of logs generated by WOL-Manager (debug, info, warning, error) |
| Configuration File | A file containing settings for WOL-Manager, typically in JSON or YAML format |

---

**Note:** This glossary is a living document and will be updated regularly as new terms are introduced or existing definitions are refined.
