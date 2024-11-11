## MAC address
* **M**edia **A**ccess **C**ontrol address)

## ARP
* 

## ICMP
* `$ ping <IP_ADDR>`

## The Stack: 4-Layer Model
* Briefly go over this, come back to it in more detail later
* [RFC-1122](https://www.rfc-editor.org/rfc/rfc1122)
* [RFC-793](https://www.rfc-editor.org/rfc/rfc793)

* old school nomenclature
```
      +---------------------+     +----------------------------+
      |     higher-level    |     | Layer 4: Application layer | <-- HTTP,HTTPS,SSH/...
      +---------------------+     +----------------------------+
      |        TCP          |     | Layer 3: Transport layer   | <-- TCP,UDP,ICMP,...
      +---------------------+     +----------------------------+
      |  internet protocol  |     | Layer 2: Netwok/IP layer   | <-- ARP,routing
      +---------------------+     +----------------------------+
      |communication network|     | Layer 1: Link layer        |
      +---------------------+     +----------------------------+
```
* OSI Model
```
+--------------------+
| Application Layer  |
+--------------------+
| Presentation Layer |
+--------------------+
| Session Layer      |
+--------------------+
| Transport layer    |
+--------------------+
| Network Layer      |
+--------------------+
| Data Link Layer    |
+--------------------+
| Physical Layer     |
+--------------------+
```

* Internet Reference Model
```
+---------------------------------+
|Application                      |
|   +---------------------------+ |
|   | Application Protocol      | |
|   +----------+----------------+ |
|   | Encoding | Session Control| |
|   +----------+----------------+ |
+---------------------------------+
|Transport                        |
|   +---------------------------+ |
|   | Transport layer           | |
|   +---------------------------+ |
+---------------------------------+
|Network                          |
|   +---------------------------+ |
|   | Internet Protocol         | |
|   +---------------------------+ |
|   | Lower network layers      | |
|   +---------------------------+ |
+---------------------------------+
|Media layers                     |
|   +---------------------------+ |
|   | Data Link Layer           | |
|   +---------------------------+ |
|   | Physical Layer            | |
|   +---------------------------+ |
+---------------------------------+
```

* current 7-layer model you'll see on all the CompTIA etc exams:
![image](https://github.com/mrlamar/basics/blob/main/stack.jpg)

* Encapsulation
![image](https://github.com/mrlamar/basics/blob/main/encapsulation.png)

## Basic shit
* [DNS basics](https://github.com/mrlamar/basics/wiki/2-%E2%80%90-Binary-basics)
* [Binary basics](https://github.com/mrlamar/basics/wiki/2-%E2%80%90-Binary-basics)

## ARP
* Layer 2 in OSI model. Broadcast msgs sent on later 2 (Data Link Layer). It does provide added features that bleed into Layer 3. Not all protocols fit the OSI model exactly.
* 

***
## RFC's
* Request for Comments
* Intentionally high-level
* Canonical source
* The implementation is coded from these specifications
* RFC's are agnostic in terms of programming language
* https://www.rfc-editor.org/rfc/rfc1180
* https://www.rfc-editor.org/rfc/rfc9293

