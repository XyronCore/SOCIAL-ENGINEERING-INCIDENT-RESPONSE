<p align="center">
  <img src="assets/trace-logo.svg" width="750" alt="TRACE">
</p>

<p align="center">
  <strong>Social Engineering Incident Response & Digital Forensics Lab</strong>
  <br><br>
  <sub>DIGITAL FORENSICS · INCIDENT RESPONSE · EVIDENCE ANALYSIS</sub>
  <br>
  <em>Every incident leaves a trace. Follow the evidence.</em>
</p>

<hr>

<table>
  <tr>
    <td width="65%" valign="middle" align="left">
      <sub>ABOUT THE PROJECT</sub>
      <h2>Understanding Digital Forensics Through Investigation</h2>
      <p>
        TRACE is a hands-on digital forensics and incident response training
        project designed to simulate the investigation of a cybersecurity
        incident in a controlled environment.
      </p>
      <p>
        Through realistic scenarios and synthetic forensic evidence,
        participants will explore how security incidents are investigated,
        how digital artifacts are examined, and how independent findings
        are correlated to reconstruct events.
      </p>
      <p>
        <strong>OPERATIONAL DESIGNATION:</strong> TRACE / DFIR-001<br>
        <strong>THREAT CLASSIFICATION:</strong> PHYSICAL-TO-DIGITAL INTRUSION<br>
        <strong>ATTACK VECTOR:</strong> ROGUE USB DEVICE<br>
        <strong>TARGET ASSET:</strong> CORPORATE WORKSTATION<br>
        <strong>INVESTIGATION PRIORITY:</strong> DIGITAL EVIDENCE ACQUISITION
      </p>
      <hr>
      <h1>INCIDENT OVERVIEW</h1>
      <p>
        An employee connects an unidentified USB device to a company workstation.
        What follows is a simulated security incident involving unauthorized
        activity, suspicious file operations, and potential data exposure.
      </p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="assets/legendary.gif"
           width="200"
           alt="Spinning USB device">
      <br><br>
      <br><br>
      <br><br>
      <strong>THE FOUND DEVICE</strong>
      <br><br>
    </td>
  </tr>
</table>

<hr>


## 📁 CASE INFORMATION

### CASE-001 — THE FOUND DEVICE

| Case Attribute | Information |
|---|---|
| **CASE REFERENCE** | CASE-001 |
| **CASE TITLE** | THE FOUND DEVICE |
| **ORGANIZATION** | Northbridge Business Solutions |
| **INCIDENT TYPE** | Suspected Physical-to-Digital Intrusion |
| **INITIAL ACCESS VECTOR** | Unidentified USB Device |
| **SUSPECTED DEVICE TYPE** | Composite USB (HID + Mass Storage) |
| **AFFECTED ASSET** | Employee Workstation |
| **INVOLVED PERSONNEL** | Daniel Reed — Administrative Department |
| **INVESTIGATION SCOPE** | Endpoint and Network Forensics |
| **CASE STATUS** | Under Investigation |
| **CASE ENVIRONMENT** | Controlled Forensic Simulation |

### INCIDENT BACKGROUND

Northbridge Business Solutions is a medium-sized business consulting company. The incident involves an employee workstation assigned to Daniel Reed, an employee in the administrative department.

The incident was reported after Daniel connected an unidentified USB device to his workstation. He had been informed that the device contained business-related documents required for an upcoming meeting.

Following the connection, unusual system activity was identified, prompting the IT department to isolate the workstation and initiate an investigation.

### INCIDENT OVERVIEW

An employee connects an unidentified USB device to a company workstation. What follows is a simulated security incident involving unauthorized activity, suspicious file operations, and potential data exposure.

### INVESTIGATIVE OBJECTIVES

The investigation aims to establish:

- How the unidentified USB device interacted with the workstation.
- Whether unauthorized commands or processes were executed.
- What system information and files were accessed.
- Whether information was staged or transferred externally.
- Whether files or system configurations were modified.
- Whether persistence mechanisms were introduced.
- What impact the incident had on the affected workstation.

The investigation must distinguish verified findings from assumptions and establish conclusions through corroborating digital evidence.

---



<hr>

<h2>USB TECHNOLOGY &amp; THE EVOLUTION OF USB SECURITY</h2>

<h3>1. What Is USB?</h3>

<p>
  USB stands for <strong>Universal Serial Bus</strong>. It is an industry-standard
  communication interface developed to provide a common way for computers and
  electronic devices to exchange data and receive power.
</p>

<p>
  Before USB became widespread, computers relied on several different
  interfaces for connecting peripherals, including serial ports, parallel
  ports, and PS/2 connectors. Each had its own requirements, limitations,
  and compatibility considerations.
</p>

<p>
  USB was designed to simplify this environment by introducing a standardized,
  hot-pluggable connection that could support many different types of
  peripherals through a common communication architecture.
</p>

<p>
  Over time, USB evolved from a relatively simple peripheral connection into
  a highly versatile interface used by keyboards, storage devices, network
  adapters, cameras, smartphones, and programmable hardware.
</p>

<p>
  However, <strong>USB is a communication standard, not a device type.</strong>
  It defines how a host and connected devices communicate. The actual
  functionality of a device depends on its hardware, firmware, descriptors,
  and supported USB device classes.
</p>

<hr>

<h3>2. Understanding USB, HID, and Mass Storage</h3>

<p>
  These terms are related, but they describe different things.
</p>

<ul>
  <li><strong>USB:</strong> The communication standard and protocol used between a host and connected devices.</li>
  <li><strong>HID (Human Interface Device):</strong> A USB device class commonly used for keyboards, mice, and other input peripherals.</li>
  <li><strong>Mass Storage:</strong> A USB device class that allows a computer to communicate with storage media, such as flash drives and external disks.</li>
</ul>

<p>
  A keyboard and a flash drive can use the same USB connector and
  communication standard while presenting completely different functionality
  to the operating system.
</p>

<h4>2.1 HID — Human Interface Device</h4>

<p>
  HID is a device class designed to provide human-interface input to a computer.
</p>

<p><strong>Common examples:</strong></p>

<ul>
  <li>Keyboards</li>
  <li>Mice</li>
  <li>Game controllers</li>
  <li>Barcode scanners</li>
</ul>

<p><strong>How Windows recognizes it</strong></p>

<p>
  A standard USB HID interface identifies itself using class code
  <code>0x03</code>. Its subclass and protocol fields can provide additional
  information about its capabilities. For example, the boot protocol values
  commonly identify keyboard and mouse interfaces.
</p>

<p>
  When Windows recognizes a HID interface, it loads the appropriate HID
  drivers and exposes its input functionality to the operating system.
</p>

<p><strong>Security implications</strong></p>

<p>
  A programmable device can present itself as a keyboard and send input to
  the computer, even if its physical appearance suggests something entirely
  different.
</p>

<h4>2.2 Mass Storage</h4>

<p>
  USB Mass Storage is a device class used to provide access to storage media.
</p>

<p><strong>Common examples:</strong></p>

<ul>
  <li>USB flash drives</li>
  <li>External hard drives</li>
  <li>USB-connected SSDs</li>
  <li>Memory card readers</li>
</ul>

<p>
  A typical USB Mass Storage interface uses class code <code>0x08</code>.
  Its subclass and protocol fields describe the storage command set and
  transport mechanism.
</p>

<table>
  <tr>
    <th>Descriptor Field</th>
    <th>Example Value</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td>Class</td>
    <td><code>0x08</code></td>
    <td>Mass Storage</td>
  </tr>
  <tr>
    <td>Subclass</td>
    <td><code>0x06</code></td>
    <td>SCSI Transparent Command Set</td>
  </tr>
  <tr>
    <td>Protocol</td>
    <td><code>0x50</code></td>
    <td>Bulk-Only Transport</td>
  </tr>
</table>

<p>
  Windows recognizes the storage interface, loads the appropriate storage
  drivers, communicates with the device, and discovers its available storage
  media.
</p>

<p>
  If a usable disk, partition, and supported filesystem are found, Windows
  can mount the volume and assign it a drive letter.
</p>

<h4>2.3 HID vs. Mass Storage</h4>

<table>
  <tr>
    <th>Feature</th>
    <th>HID</th>
    <th>Mass Storage</th>
  </tr>
  <tr>
    <td>Main Purpose</td>
    <td>Input</td>
    <td>Data storage</td>
  </tr>
  <tr>
    <td>Typical Device</td>
    <td>Keyboard</td>
    <td>Flash drive</td>
  </tr>
  <tr>
    <td>USB Class Code</td>
    <td><code>0x03</code></td>
    <td><code>0x08</code></td>
  </tr>
  <tr>
    <td>Windows Subsystem</td>
    <td>HID / Input</td>
    <td>Storage</td>
  </tr>
  <tr>
    <td>Drive Letter</td>
    <td>No</td>
    <td>Usually, if a volume is mounted</td>
  </tr>
  <tr>
    <td>Security Concern</td>
    <td>Unauthorized input</td>
    <td>Malicious files and device-level attacks</td>
  </tr>
</table>

<p>
  A device can also expose both classes simultaneously. Such a device is
  known as a <strong>composite USB device</strong>.
</p>

<h4>2.4 Composite USB Devices</h4>

<p>
  A composite USB device is a single physical device that exposes multiple
  USB interfaces through one connection.
</p>

<p>For example, one device may expose:</p>

<ul>
  <li>A HID interface that behaves like a keyboard.</li>
  <li>A Mass Storage interface that provides access to files.</li>
</ul>

<p>
  Windows can enumerate these interfaces separately, even though they belong
  to the same physical USB device.
</p>

<p>
  This distinction is particularly important when investigating CASE-001:
  multiple device entries do not necessarily represent multiple physical
  devices.
</p>

<hr>

<h3>3. How Does a USB Device Identify Itself?</h3>

<p>
  When a USB device is connected, the operating system communicates with it
  and retrieves information describing its identity and capabilities.
  This process is known as <strong>USB enumeration</strong>.
</p>

<p>
  During enumeration, the host requests information from the device through
  standard USB control transfers. The device responds with descriptors that
  describe its configuration and functionality.
</p>

<h4>3.1 Device Controllers and Firmware</h4>

<p>
  A USB peripheral contains electronic components responsible for controlling
  its operation and communicating with the host. Depending on the device,
  this may involve a dedicated USB controller, a microcontroller with
  integrated USB functionality, or a more complex controller architecture.
</p>

<p>
  The device's firmware determines how it responds to USB requests and what
  information it presents to the host.
</p>

<p>For example, programmable hardware can be configured to present itself as:</p>

<ul>
  <li>A USB keyboard.</li>
  <li>A USB storage device.</li>
  <li>A network adapter.</li>
  <li>A composite device exposing multiple interfaces.</li>
</ul>

<p>
  The operating system identifies the functionality a device presents through
  its USB interface, not necessarily what the device physically looks like.
</p>

<h4>3.2 Host Controller vs. Device Controller</h4>

<p><strong>USB Host Controller</strong></p>

<p>
  The host controller is part of the computer. It manages communication
  between the operating system and connected USB devices. Modern computers
  commonly use the xHCI (Extensible Host Controller Interface) architecture
  to manage USB communication.
</p>

<p><strong>USB Device Controller</strong></p>

<p>
  The device-side controller manages the peripheral's USB communication.
  Its firmware and hardware determine how the device responds to the host
  and which capabilities it exposes.
</p>

<h4>3.3 The Main USB Identifiers</h4>

<table>
  <tr>
    <th>Identifier</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>VID</td>
    <td>Vendor ID — identifies the registered USB vendor.</td>
  </tr>
  <tr>
    <td>PID</td>
    <td>Product ID — identifies a product assigned by that vendor.</td>
  </tr>
  <tr>
    <td>Device Class</td>
    <td>Describes the device's overall class, when specified at device level.</td>
  </tr>
  <tr>
    <td>Interface Class</td>
    <td>Describes the functionality of an individual interface.</td>
  </tr>
  <tr>
    <td>Subclass</td>
    <td>Provides additional classification information.</td>
  </tr>
  <tr>
    <td>Protocol</td>
    <td>Describes the communication protocol used by an interface.</td>
  </tr>
  <tr>
    <td>Serial Number</td>
    <td>Optional device-specific identification string.</td>
  </tr>
  <tr>
    <td>MI</td>
    <td>Windows interface identifier used for individual interfaces of composite devices.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="58%" valign="top">
      <h4>Vendor ID and Product ID</h4>
      <p>
        USB devices commonly identify their manufacturer and product using
        two hexadecimal identifiers.
      </p>
      <pre><code>USB\VID_1234&amp;PID_5678</code></pre>
      <ul>
        <li><code>VID_1234</code> — Vendor identifier.</li>
        <li><code>PID_5678</code> — Product identifier.</li>
      </ul>
      <p>
        These example values are illustrative and do not identify the actual
        CASE-001 device.
      </p>
    </td>
    <td width="42%" align="center" valign="middle">
      <!-- IMAGE PLACEHOLDER: Hardware ID example from Windows Device Manager -->
      <img src="assets/usb-hardware-id.png"
           width="100%"
           alt="Example of USB hardware IDs in Windows Device Manager">
      <sub>EXAMPLE: WINDOWS HARDWARE IDENTIFICATION</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="58%" valign="top">
      <h4>Interface Identifiers (MI)</h4>
      <p>
        Composite devices can expose multiple interfaces. Windows may identify
        individual interfaces using an interface number.
      </p>
      <pre><code>USB\VID_1234&amp;PID_5678&amp;MI_00
USB\VID_1234&amp;PID_5678&amp;MI_01</code></pre>
      <p>
        <code>MI</code> means Multiple Interface. The numbers identify
        individual interfaces, not their function.
      </p>
      <p>
        Investigators must examine the USB descriptors to determine whether
        an interface is HID, Mass Storage, or another device class.
      </p>
    </td>
    <td width="42%" align="center" valign="middle">
      <!-- IMAGE PLACEHOLDER: Composite USB device showing multiple interfaces -->
      <img src="assets/usb-composite-interfaces.png"
           width="100%"
           alt="Example of multiple interfaces belonging to a composite USB device">
      <sub>EXAMPLE: COMPOSITE DEVICE INTERFACES</sub>
    </td>
  </tr>
</table>

<h4>3.4 Device Instance Paths</h4>

<p>
  Windows assigns device instance paths to distinguish individual device
  instances.
</p>

<pre><code>USB\VID_1234&amp;PID_5678\ABCDEF123456</code></pre>

<p>This identifier can contain:</p>

<ul>
  <li>The device enumerator.</li>
  <li>Vendor and product identifiers.</li>
  <li>An instance-specific identifier.</li>
</ul>

<p>
  Forensic investigators can use instance paths to correlate device entries
  across Windows artifacts.
</p>

<h4>3.5 USB Descriptors</h4>

<p>
  USB descriptors provide technical information about a device and its
  interfaces.
</p>

<table>
  <tr>
    <th>Descriptor</th>
    <th>Information Provided</th>
  </tr>
  <tr>
    <td>Device Descriptor</td>
    <td>Vendor ID, Product ID, USB version and device-level information.</td>
  </tr>
  <tr>
    <td>Configuration Descriptor</td>
    <td>Available configurations and their interfaces.</td>
  </tr>
  <tr>
    <td>Interface Descriptor</td>
    <td>Interface class, subclass and protocol.</td>
  </tr>
  <tr>
    <td>Endpoint Descriptor</td>
    <td>Communication endpoints and transfer characteristics.</td>
  </tr>
  <tr>
    <td>String Descriptor</td>
    <td>Optional manufacturer, product and serial-number strings.</td>
  </tr>
</table>

<p>
  The Interface Descriptor is particularly important when distinguishing
  HID from Mass Storage.
</p>

<p>
  <strong>Important:</strong> VID, PID, and descriptors are identification
  information, not security credentials. Programmable or modified devices
  can present misleading information. They help investigators identify
  devices, but they do not establish trust.
</p>

<hr>

<h3>4. The Evolution of USB Interfaces</h3>

<p>
  Before USB became the standard connection for computer peripherals,
  manufacturers relied on several different interfaces. Each served a
  particular purpose and often required dedicated ports and connectors.
</p>

<p>
  The following progression illustrates how computer connectivity evolved
  toward the universal interface used today.
</p>

<table>
  <tr>
    <td width="72%" valign="middle">
      <strong>Serial Port (RS-232)</strong>
      <p>
        An older communication interface used for devices such as modems,
        serial terminals, and industrial equipment. It transmitted data
        serially and was commonly found on older desktop computers.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">
      <img src="assets/serial-port.gif"
           width="100%"
           alt="Serial port connector">
    </td>
  </tr>

  <tr>
    <td width="72%" valign="middle">
      <strong>Parallel Port (IEEE 1284)</strong>
      <p>
        Commonly used by older printers and scanners. It transmitted multiple
        bits simultaneously through separate data lines and typically used
        a larger connector.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">

      <img src="assets/parallel-port.gif"
           width="100%"
           alt="Parallel port connector">
    </td>
  </tr>

  <tr>
    <td width="72%" valign="middle">
      <strong>PS/2 Interface</strong>
      <p>
        A dedicated connection historically used for keyboards and mice.
        It used separate connectors and was not designed around the same
        universal, hot-pluggable architecture introduced by USB.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">
      <img src="assets/ps2-port.gif"
           width="100%"
           alt="PS/2 keyboard and mouse connectors">
    </td>
  </tr>

  <tr>
    <td width="72%" valign="middle">
      <strong>USB Type-A and Type-B</strong>
      <p>
        USB introduced a standardized approach to connecting many different
        peripherals. Type-A became common on computers, while Type-B was
        frequently used by printers and other peripherals.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">
      <img src="assets/usb-type-ab.gif"
           width="100%"
           alt="USB Type-A and Type-B connectors">
    </td>
  </tr>

  <tr>
    <td width="72%" valign="middle">
      <strong>Mini-USB and Micro-USB</strong>
      <p>
        Smaller connectors developed for compact electronics, cameras,
        smartphones, and portable devices. Micro-USB became especially
        widespread in older mobile devices.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">
      <img src="assets/mini-micro-usb.gif"
           width="100%"
           alt="Mini USB and Micro USB connectors">
    </td>
  </tr>

  <tr>
    <td width="72%" valign="middle">
      <strong>USB Type-C</strong>
      <p>
        A reversible connector used by modern computers, smartphones,
        storage devices, and other peripherals. Depending on the hardware,
        it can support different USB generations and additional capabilities.
      </p>
    </td>
    <td width="28%" align="center" valign="middle">
      <img src="assets/usb-type-c.gif"
           width="100%"
           alt="USB Type-C connector">
    </td>
  </tr>
</table>

<h4>USB Specification Timeline</h4>

<table>
  <tr>
    <th>Generation</th>
    <th>Introduction</th>
    <th>Maximum Theoretical Data Rate</th>
  </tr>
  <tr>
    <td>USB 1.0</td>
    <td>1996</td>
    <td>12 Mbps</td>
  </tr>
  <tr>
    <td>USB 1.1</td>
    <td>1998</td>
    <td>12 Mbps</td>
  </tr>
  <tr>
    <td>USB 2.0</td>
    <td>2000</td>
    <td>480 Mbps</td>
  </tr>
  <tr>
    <td>USB 3.0</td>
    <td>2008</td>
    <td>5 Gbps</td>
  </tr>
  <tr>
    <td>USB 3.1</td>
    <td>2013</td>
    <td>Up to 10 Gbps</td>
  </tr>
  <tr>
    <td>USB 3.2</td>
    <td>2017</td>
    <td>Up to 20 Gbps</td>
  </tr>
  <tr>
    <td>USB4</td>
    <td>2019</td>
    <td>Up to 40 Gbps</td>
  </tr>
  <tr>
    <td>USB4 Version 2.0</td>
    <td>2022</td>
    <td>Up to 80 Gbps</td>
  </tr>
</table>

<p>
  These are specification-level maximum rates, not guaranteed real-world
  transfer speeds. Actual performance depends on the device, host, cable,
  controller, and negotiated connection mode.
</p>

<p>
  <strong>Note:</strong> A connector's physical shape does not determine its
  USB generation or device class. USB Type-C is a connector design, not a
  USB speed or protocol by itself.
</p>

<hr>

<h3>5. The Evolution of USB Security</h3>

<p>
  For many years, USB was primarily viewed as a convenient way to connect
  peripherals and transfer files. Security concerns existed, but removable
  media was often treated as an ordinary peripheral rather than a potential
  attack surface.
</p>

<p>
  As programmable microcontrollers became cheaper and more accessible,
  researchers demonstrated that USB hardware could present unexpected
  identities and capabilities.
</p>

<table>
  <tr>
    <td width="62%" valign="top">
      <h4>USB Rubber Ducky</h4>
      <p>
        The USB Rubber Ducky is a well-known example of a programmable USB
        device that presents itself as a HID keyboard rather than behaving
        like an ordinary storage device.
      </p>
      <p>
        It can send preprogrammed keystrokes to a connected computer,
        demonstrating how a device's physical appearance can be misleading.
      </p>
      <p>
        This introduced a practical security concern: a device that looks
        like a flash drive may actually expose keyboard functionality.
      </p>
    </td>
    <td width="38%" align="center" valign="middle">
      <!-- IMAGE PLACEHOLDER: USB Rubber Ducky GIF -->
      <img src="assets/usb-rubber-ducky.gif"
           width="100%"
           alt="USB Rubber Ducky device">
      <sub>USB RUBBER DUCKY</sub>
    </td>
  </tr>
</table>

<h4>BadUSB</h4>

<p>
  BadUSB research demonstrated that programmable USB device firmware could
  be modified to impersonate different types of peripherals.
</p>

<p>
  A compromised device could potentially present itself as a keyboard,
  network adapter, or another USB device class, depending on its hardware
  and firmware capabilities.
</p>

<h4>USB2Shell</h4>

<p>
  USB2Shell (CVE-2026-98232) demonstrated another category of risk. Rather
  than relying on keyboard injection or malicious files, this vulnerability
  involved the Linux kernel's SCSI storage-device probing code.
</p>

<p>
  A specially crafted USB storage device could exploit insufficient
  validation of device-provided data during automatic device scanning.
</p>

<p>
  The important lesson is that a USB device can expose the host to risk
  during communication and device initialization itself, before a user
  opens a file or a storage volume is mounted.
</p>

<p>
  These developments changed how security professionals approach removable
  hardware. USB security is no longer just a question of whether a file
  contains malware. The device's identity, firmware, descriptors, interfaces,
  and communication behavior can all matter.
</p>

<hr>

<h3>6. Modern USB Security and Device Control</h3>

<p>
  Modern endpoint protection uses several layers of controls to reduce the
  risks associated with removable devices.
</p>

<p>
  It is important to understand that antivirus products do not all use the
  same process. Not every connected USB device is automatically placed
  inside a sandbox, and not every device is released after a behavioral scan.
</p>

<h4>6.1 Device Identification and Policy Enforcement</h4>

<p>
  When a device is connected, the operating system enumerates it and
  retrieves its descriptors.
</p>

<p>
  Endpoint security products and operating-system device-control policies
  can use information such as:
</p>

<ul>
  <li>Vendor ID and Product ID.</li>
  <li>Device instance ID.</li>
  <li>Device interface and setup class.</li>
  <li>Serial number, when available.</li>
  <li>Device type and supported capabilities.</li>
</ul>

<p>Based on organizational policy, a device may be:</p>

<ul>
  <li>Allowed.</li>
  <li>Blocked.</li>
  <li>Restricted to read-only access.</li>
  <li>Allowed only for approved users or device groups.</li>
  <li>Logged for security monitoring.</li>
</ul>

<h4>6.2 Storage Scanning and File Inspection</h4>

<p>
  When a storage device is allowed to initialize and its filesystem becomes
  accessible, endpoint protection can inspect its contents.
</p>

<p>This may involve:</p>

<ul>
  <li>Signature-based malware detection.</li>
  <li>Heuristic analysis.</li>
  <li>Static file inspection.</li>
  <li>Reputation checks.</li>
  <li>Cloud-assisted analysis.</li>
  <li>Behavioral analysis of suspicious files in an isolated environment.</li>
</ul>

<p>
  Some enterprise solutions also use removable-media scanning or controlled
  access policies to prevent files from being read or executed until
  security checks have been completed.
</p>

<h4>6.3 Sandboxing and Behavioral Analysis</h4>

<p>
  Sandboxing is used to isolate suspicious files or processes from the main
  operating environment.
</p>

<p>
  For example, a suspicious executable found on removable storage may be
  analyzed in a controlled virtual environment to observe its behavior.
</p>

<p>The analysis may look for:</p>

<ul>
  <li>Unexpected process creation.</li>
  <li>Attempts to modify system configuration.</li>
  <li>Suspicious file operations.</li>
  <li>Network communication.</li>
  <li>Attempts to establish persistence.</li>
  <li>Other indicators associated with malicious activity.</li>
</ul>

<p>
  The results can be compared with known malware signatures, behavioral
  rules, and threat intelligence.
</p>

<p>
  However, file sandboxing and USB-device isolation are not the same thing.
  An ordinary file-analysis sandbox does not necessarily isolate the USB
  controller, HID interface, or low-level communication between the device
  and the operating system.
</p>

<h4>6.4 USB Isolation and Controlled Media Transfer</h4>

<p>
  More specialized security solutions can place an intermediary between
  an untrusted USB device and a protected workstation.
</p>

<p>
  This may be implemented through dedicated hardware, a controlled transfer
  station, or a device-isolation platform.
</p>

<p>A simplified workflow looks like this:</p>

<ol>
  <li>An untrusted USB device is connected to the inspection system.</li>
  <li>The system examines its identity, interfaces, and available storage.</li>
  <li>Files are extracted into a controlled environment.</li>
  <li>The extracted content is scanned and, where supported, sanitized.</li>
  <li>Only approved content is transferred to the protected workstation.</li>
</ol>

<p>
  In stronger isolation designs, the original device is never directly
  exposed to the protected workstation. Instead, the workstation receives
  a newly presented, controlled storage device containing approved files.
</p>

<h4>6.5 Why a Drive Letter Does Not Mean a Device Is Safe</h4>

<p>
  On Windows, assigning a drive letter is part of the storage and
  volume-management process.
</p>

<p>
  The operating system must recognize the storage device, discover an
  accessible volume, and mount a supported filesystem before a drive letter
  can normally be assigned.
</p>

<p>
  An antivirus product may block access to a device or restrict its files
  through policy, but the existence of a drive letter is not proof that
  the device has passed a security inspection.
</p>

<p>
  Likewise, preventing a storage device from mounting does not necessarily
  prevent its USB interface from communicating with the host.
</p>

<p>
  This is especially important for HID devices and vulnerabilities that
  occur during early device enumeration or driver processing.
</p>

<hr>

<h3>7. The Security Lesson</h3>

<p>
  USB security requires more than scanning files after a storage device
  has been connected.
</p>

<p>
  A complete defensive strategy considers the entire process:
</p>

<p align="center">
  <strong>
    Physical Connection &rarr; USB Enumeration &rarr; Device Identification
    &rarr; Driver Initialization &rarr; Interface Access
    &rarr; Storage Mounting or Input Processing
    &rarr; File Inspection and Monitoring
  </strong>
</p>

<p>
  Security controls must account for the risks at each stage.
</p>

<p>
  This is why USB device control, hardware allow-listing, operating-system
  updates, endpoint monitoring, removable-media scanning, and physical
  port restrictions are all relevant.
</p>

<p>
  For CASE-001, these concepts provide the technical foundation for examining
  how an unidentified USB device was recognized by Windows, which interfaces
  it exposed, and whether its behavior was consistent with its apparent
  identity.
</p>

<hr>
