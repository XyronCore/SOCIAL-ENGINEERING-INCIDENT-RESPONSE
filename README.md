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

<h2>USB DEVICE FUNDAMENTALS</h2>

<p>
  Before examining CASE-001, it is important to understand how USB devices
  communicate with a computer, how Windows identifies them, and how different
  USB device classes can be distinguished during forensic analysis.
</p>

<h3>1. Understanding USB Devices</h3>

<p>
  USB (Universal Serial Bus) is a standard used to connect peripherals and
  other devices to a computer. However, USB does not describe just one type
  of device. It supports several device classes, each defining how a device
  communicates with the operating system.
</p>

<p>
  For example, a USB keyboard and a USB flash drive may use the same physical
  connector, but Windows interacts with them differently because they serve
  different functions.
</p>

<h3>1.1 USB HID — Human Interface Device</h3>

<p>
  A Human Interface Device (HID) is a device class designed for peripherals
  that allow users to interact with a computer or provide human-interface
  input.
</p>

<p><strong>Common examples:</strong></p>

<ul>
  <li>Keyboards</li>
  <li>Computer mice</li>
  <li>Game controllers</li>
  <li>Barcode scanners</li>
  <li>Other input devices</li>
</ul>

<p><strong>How Windows recognizes it</strong></p>

<p>
  Windows identifies HID devices through their USB descriptors and interface
  class information. A standard USB HID interface uses the following values:
</p>

<table>
  <tr>
    <th>Descriptor Field</th>
    <th>Value</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td>Class Code</td>
    <td><code>0x03</code></td>
    <td>Human Interface Device</td>
  </tr>
  <tr>
    <td>Subclass</td>
    <td><code>0x00</code></td>
    <td>No subclass specified</td>
  </tr>
  <tr>
    <td>Protocol</td>
    <td><code>0x01</code></td>
    <td>Keyboard</td>
  </tr>
  <tr>
    <td>Protocol</td>
    <td><code>0x02</code></td>
    <td>Mouse</td>
  </tr>
</table>

<p>
  These values describe the interface, not necessarily the entire physical
  device.
</p>

<p><strong>Security implications</strong></p>

<p>
  A device presenting itself as a keyboard can send keystrokes to a computer.
  This creates the possibility of keyboard injection, where a malicious device
  simulates user input to interact with the operating system.
</p>

<p>
  This is relevant to CASE-001 because the unidentified USB device may expose
  a keyboard-like interface.
</p>

<h3>1.2 USB Mass Storage</h3>

<p>
  USB Mass Storage is a device class used to provide access to storage media,
  allowing a computer to read and potentially write files.
</p>

<p><strong>Common examples:</strong></p>

<ul>
  <li>USB flash drives</li>
  <li>External USB hard drives</li>
  <li>USB-connected SSDs</li>
  <li>Memory card readers</li>
</ul>

<p><strong>How Windows recognizes it</strong></p>

<p>
  A typical USB Mass Storage interface uses the following descriptor values:
</p>

<table>
  <tr>
    <th>Descriptor Field</th>
    <th>Value</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td>Class Code</td>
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
  Once recognized and successfully initialized, Windows can expose the storage
  device through its storage subsystem. A supported partition and filesystem
  may then become accessible through File Explorer.
</p>

<p><strong>Security implications</strong></p>

<p>
  Removable storage can introduce files into a workstation. These files might
  be legitimate documents, scripts, executables, or malicious content disguised
  as ordinary business material.
</p>

<p>
  Unlike HID, which provides an input interface, Mass Storage provides access
  to stored data.
</p>

<h3>1.3 HID vs. Mass Storage</h3>

<table>
  <tr>
    <th>Characteristic</th>
    <th>HID</th>
    <th>Mass Storage</th>
  </tr>
  <tr>
    <td>Primary Purpose</td>
    <td>User input</td>
    <td>Data storage</td>
  </tr>
  <tr>
    <td>Examples</td>
    <td>Keyboard, mouse</td>
    <td>Flash drive, external disk</td>
  </tr>
  <tr>
    <td>USB Class Code</td>
    <td><code>0x03</code></td>
    <td><code>0x08</code></td>
  </tr>
  <tr>
    <td>Windows Interaction</td>
    <td>Input subsystem</td>
    <td>Storage subsystem</td>
  </tr>
  <tr>
    <td>Main Security Concern</td>
    <td>Unauthorized input</td>
    <td>Malicious files or data transfer</td>
  </tr>
</table>

<h3>1.4 Composite USB Devices</h3>

<p>
  A composite USB device is a single physical device that exposes multiple
  USB interfaces through one connection.
</p>

<p>
  For example, one device may expose:
</p>

<ul>
  <li>A HID interface that behaves like a keyboard.</li>
  <li>A Mass Storage interface that provides access to files.</li>
</ul>

<p>
  Windows can enumerate these interfaces separately, even though they belong
  to the same physical USB device.
</p>

<p><strong>Relevance to CASE-001</strong></p>

<p>
  The device under investigation is suspected of being a composite USB device.
  Investigators must determine whether the connected hardware exposed multiple
  interfaces rather than assuming that every device entry in Windows represents
  a separate physical USB device.
</p>

<hr>

<h2>USB DEVICE IDENTIFICATION</h2>

<p>
  When examining a USB device, investigators need to establish what the device
  is, how Windows identified it, and which interfaces it exposed. Several
  identifiers help with this process.
</p>

<h3>2.1 Vendor ID (VID) and Product ID (PID)</h3>

<p>
  USB devices commonly identify their manufacturer and product using two
  hexadecimal identifiers.
</p>

<table>
  <tr>
    <th>Identifier</th>
    <th>Meaning</th>
  </tr>
  <tr>
    <td>VID</td>
    <td>Vendor ID — identifies the registered USB vendor.</td>
  </tr>
  <tr>
    <td>PID</td>
    <td>Product ID — identifies a product assigned by that vendor.</td>
  </tr>
</table>

<p><strong>Example:</strong></p>

<pre><code>USB\VID_1234&amp;PID_5678</code></pre>

<ul>
  <li><code>VID_1234</code> — Vendor identifier.</li>
  <li><code>PID_5678</code> — Product identifier.</li>
</ul>

<p>
  These example values are illustrative and do not identify the actual
  CASE-001 device.
</p>

<p>
  VID and PID help identify a device, but they do not prove that the device is
  genuine. Programmable USB hardware can present misleading identification
  information.
</p>

<h3>2.2 Interface Identifiers (MI)</h3>

<p>
  Composite devices can expose multiple interfaces. Windows may identify
  individual interfaces using an interface number such as:
</p>

<pre><code>USB\VID_1234&amp;PID_5678&amp;MI_00
USB\VID_1234&amp;PID_5678&amp;MI_01</code></pre>

<p>
  <code>MI</code> means Multiple Interface.
</p>

<ul>
  <li><code>MI_00</code> — One interface.</li>
  <li><code>MI_01</code> — Another interface.</li>
</ul>

<p>
  The numbers identify interfaces, not their function. Investigators must
  examine the USB descriptors to determine whether an interface is HID,
  Mass Storage, or another device class.
</p>

<h3>2.3 Device Instance Paths</h3>

<p>
  Windows assigns device instance paths to distinguish individual device
  instances.
</p>

<p><strong>Example:</strong></p>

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

<h3>2.4 USB Descriptors</h3>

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
  The Interface Descriptor is particularly important when distinguishing HID
  from Mass Storage.
</p>

<hr>

<h2>WINDOWS USB RECOGNITION &amp; FORENSIC ARTIFACTS</h2>

<p>
  Windows maintains device information in several locations. These sources
  can help investigators identify connected devices, examine their properties,
  and reconstruct aspects of device installation and recognition.
</p>

<h3>3.1 Device Manager</h3>

<p>
  Device Manager provides a graphical overview of recognized hardware. It can
  be used to inspect device categories, hardware IDs, device status, and
  driver information.
</p>

<p>Investigators can use it to:</p>

<ul>
  <li>Identify devices under Human Interface Devices.</li>
  <li>Identify storage devices under Disk drives.</li>
  <li>Inspect hardware IDs and device properties.</li>
  <li>Examine device status and driver information.</li>
</ul>

<h3>3.2 USB Device Tree Viewer</h3>

<p>
  USB Device Tree Viewer (USBTreeView) is a utility that displays the USB
  topology and detailed information about connected USB devices.
</p>

<p>It can help identify:</p>

<ul>
  <li>Vendor ID and Product ID.</li>
  <li>Device and interface descriptors.</li>
  <li>Interface class, subclass and protocol.</li>
  <li>USB configurations and endpoints.</li>
  <li>How devices are connected through USB hubs and ports.</li>
</ul>

<h3>3.3 Windows Registry</h3>

<p>
  Windows stores information about enumerated USB devices and their
  installation in the Registry.
</p>

<p><strong>Important Registry locations:</strong></p>

<pre><code>HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USB</code></pre>

<p>
  Contains information about enumerated USB devices.
</p>

<pre><code>HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR</code></pre>

<p>
  Contains information about enumerated USB storage devices.
</p>

<pre><code>HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\DeviceClasses</code></pre>

<p>
  Contains device interface registration information.
</p>

<p>
  Registry artifacts must be interpreted in context. A registry entry alone
  does not prove that a device was actively used at a particular time.
</p>

<h3>3.4 SetupAPI Device Installation Log</h3>

<p>
  Windows maintains a device installation log that can provide useful
  information about hardware installation and recognition.
</p>

<p><strong>Location:</strong></p>

<pre><code>C:\Windows\INF\setupapi.dev.log</code></pre>

<p>
  This log records information about Windows device installation operations.
  It can help establish when Windows processed a device installation and
  what device information was recorded.
</p>

<h3>3.5 PowerShell</h3>

<p>
  PowerShell provides built-in commands that can query Plug and Play devices
  and retrieve information about hardware recognized by Windows.
</p>

<p><strong>Example:</strong></p>

<pre><code>Get-PnpDevice</code></pre>

<p>
  This command lists Plug and Play devices recognized by Windows. Additional
  properties can be retrieved to investigate specific devices.
</p>

<hr>

<h2>USB SECURITY IMPLICATIONS</h2>

<p>
  Understanding USB device classes is important because different interfaces
  introduce different security risks.
</p>

<table>
  <tr>
    <th>Technique</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Keyboard Injection</td>
    <td>A device presents itself as a keyboard and sends unauthorized input.</td>
  </tr>
  <tr>
    <td>Malicious Removable Media</td>
    <td>Storage devices introduce malicious or deceptive files.</td>
  </tr>
  <tr>
    <td>Device Impersonation</td>
    <td>Hardware presents misleading identity information.</td>
  </tr>
  <tr>
    <td>Composite Device Abuse</td>
    <td>Multiple interfaces are exposed through one physical device.</td>
  </tr>
  <tr>
    <td>BadUSB</td>
    <td>Malicious or modified USB firmware causes a device to behave in an unexpected way.</td>
  </tr>
</table>

<p>
  These techniques are relevant to CASE-001 because the presence of a USB
  device does not automatically explain what it did. Investigators must
  correlate its hardware identity, interface descriptors, Windows artifacts,
  and subsequent system activity.
</p>

<hr>
