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

<h2>THE ATTACK SURFACE: WHEN A USB DEVICE IS MORE THAN STORAGE</h2>
<p>
  The attack surface begins when an unfamiliar device is physically connected
  to a workstation. The risk is not limited to files stored on the device:
  the computer must first communicate with the device, identify its interfaces,
  and initialize the appropriate drivers.
</p>
<p>
  A USB device can expose one or more functions. Depending on its hardware
  and firmware, it may behave as a keyboard, storage device, network adapter,
  or a composite device that exposes several functions at once.
</p>
<p>
  In this project, the simulated attack uses a programmable USB device with
  HID functionality. The device is designed to demonstrate how a connection
  that appears ordinary can introduce unexpected input and trigger activity
  on a workstation.
</p>
<h3>1. USB, HID, Mass Storage, and Network Interfaces</h3>
<p>
  USB stands for <strong>Universal Serial Bus</strong>. It is a communication
  standard that allows a computer, acting as the host, to communicate with
  connected peripherals. USB does not describe one specific type of device.
  The device class and its interfaces describe the functions it offers.
</p>
<table>
  <tr>
    <th>Term</th>
    <th>What it describes</th>
    <th>Common example</th>
  </tr>
  <tr>
    <td><strong>USB</strong></td>
    <td>The connection and communication standard.</td>
    <td>USB-connected peripheral</td>
  </tr>
  <tr>
    <td><strong>HID</strong></td>
    <td>A device class for human input and control.</td>
    <td>Keyboard or mouse</td>
  </tr>
  <tr>
    <td><strong>Mass Storage</strong></td>
    <td>A device class that provides access to storage media.</td>
    <td>Flash drive or external disk</td>
  </tr>
  <tr>
    <td><strong>USB Network Interface</strong></td>
    <td>A network function exposed over USB.</td>
    <td>USB Ethernet adapter or tethering interface</td>
  </tr>
</table>
<h4>HID — Human Interface Device</h4>
<p>
  HID is commonly used by keyboards, mice, game controllers, barcode scanners,
  and other input peripherals. A standard USB HID interface uses interface
  class code <code>0x03</code>. A device presenting this interface can send
  input reports to the host, much like a conventional keyboard or mouse.
</p>
<h4>Mass Storage</h4>
<p>
  USB Mass Storage provides access to storage media such as flash drives,
  external hard disks, and card readers. A common Mass Storage interface uses
  class code <code>0x08</code>. Windows loads the relevant storage drivers,
  discovers the disk and its volumes, and may assign a drive letter if a
  supported volume can be mounted.
</p>
<h4>Network Interfaces</h4>
<p>
  Some USB devices expose network connectivity. Examples include USB Ethernet
  adapters and phones providing USB tethering. These functions may use USB
  networking specifications such as CDC Ethernet or vendor-specific
  implementations such as RNDIS. Their descriptors and driver support allow
  the operating system to create a network interface.
</p>
<h4>Composite USB Devices</h4>
<p>
  A composite device is one physical USB device that exposes multiple
  interfaces. For example, a single device may provide both HID input and
  Mass Storage. Windows can create separate device entries for those
  interfaces even though they belong to one physical device.
</p>
<p>
  This matters during an investigation: several Windows device entries do
  not automatically mean that several physical USB devices were connected.
  Investigators must correlate parent devices, interface identifiers,
  instance paths, and connection records.
</p>
<hr>
<h3>2. What Is Inside a USB Peripheral?</h3>
<p>
  A USB peripheral is not simply a connector attached to a collection of
  memory chips. It contains electronic components that control the device
  and manage communication with the host.
</p>
<p>
  Depending on the device, this may include a microcontroller, a dedicated
  USB device controller, a storage controller, flash memory, and supporting
  circuitry. Some components may be integrated into one chip.
</p>
<ul>
  <li><strong>Microcontroller / device controller:</strong> manages the device's operation and USB communication.</li>
  <li><strong>Firmware:</strong> controls how the device responds to USB requests and which functions it presents.</li>
  <li><strong>Flash controller:</strong> manages access to NAND flash in many storage devices.</li>
  <li><strong>Network controller:</strong> provides the hardware function for a network interface when the device supports one.</li>
</ul>
<p>
  The host computer also has a USB controller. The <strong>USB host
  controller</strong> manages USB communication on the computer side, while
  the <strong>USB device controller</strong> manages the peripheral's
  communication on the device side. They are not the same component.
</p>
<h4>Firmware Determines What the Device Presents</h4>
<p>
  During connection, the host requests information from the device. The
  device responds using USB descriptors and other protocol messages. Its
  firmware controls those responses, including the functions and identity
  information it presents.
</p>
<p>
  A programmable device can therefore be configured to present itself as
  a keyboard, a storage device, a network interface, or a combination of
  functions, provided its hardware and firmware support them.
</p>
<p>
  This does not mean that the operating system can be made to accept any
  arbitrary function. The device must communicate using the expected USB
  protocol, and the host must have a compatible driver or class driver.
  However, the operating system generally has to process the device's
  declarations before it can decide how to handle the device.
</p>
<hr>
<h3>3. How the Operating System Recognizes a USB Device</h3>
<p>
  When a USB device is connected, the host detects the connection and begins
  <strong>USB enumeration</strong>. It requests descriptors that describe
  the device, its configurations, interfaces, and endpoints.
</p>
<p>
  Windows uses the information it receives, together with its Plug and Play
  database and available driver packages, to identify the device and select
  an appropriate driver. Depending on the device, identification can involve
  its Vendor ID (VID), Product ID (PID), class information, compatible IDs,
  and other properties.
</p>
<h4>Important USB Identifiers</h4>
<table>
  <tr>
    <th>Identifier</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>VID</td>
    <td>Vendor ID, associated with the device vendor.</td>
  </tr>
  <tr>
    <td>PID</td>
    <td>Product ID, assigned by the vendor to identify a product.</td>
  </tr>
  <tr>
    <td>Device Class</td>
    <td>Describes the overall device class when specified at device level.</td>
  </tr>
  <tr>
    <td>Interface Class</td>
    <td>Describes the function of an individual interface.</td>
  </tr>
  <tr>
    <td>Subclass and Protocol</td>
    <td>Provide more detail about an interface's function and communication method.</td>
  </tr>
  <tr>
    <td>Serial Number</td>
    <td>An optional device-provided identifier; not every device supplies one.</td>
  </tr>
  <tr>
    <td>Device Instance Path</td>
    <td>A Windows identifier used to distinguish a device instance.</td>
  </tr>
  <tr>
    <td>MI</td>
    <td>A Windows interface identifier commonly seen on individual interfaces of composite devices.</td>
  </tr>
</table>
<h4>Example: Vendor and Product IDs</h4>
<pre><code>USB\VID_1234&amp;PID_5678</code></pre>
<ul>
  <li><code>VID_1234</code> — illustrative Vendor ID.</li>
  <li><code>PID_5678</code> — illustrative Product ID.</li>
</ul>
<p>
  These example values are placeholders and do not identify the actual
  CASE-001 device.
</p>
<h4>Example: Interface Identification</h4>
<pre><code>USB\VID_1234&amp;PID_5678&amp;MI_00
USB\VID_1234&amp;PID_5678&amp;MI_01</code></pre>
<p>
  Windows may use an <code>MI_XX</code> suffix to distinguish interface
  device nodes belonging to a composite device. The number identifies an
  interface; it does not, by itself, tell the investigator whether that
  interface is HID or Mass Storage. The USB interface descriptors must be
  examined to determine its function.
</p>
<h4>Can a USB Device Misrepresent Itself?</h4>
<p>
  USB identity information is not a security certificate. A programmable
  device can present chosen product strings, identifiers, or interface
  descriptions, subject to the capabilities of its controller and firmware.
  Some identifiers can be copied or spoofed by another device.
</p>
<p>
  For example, a device that looks like a flash drive may expose a keyboard
  interface. The operating system responds to the interfaces it enumerates,
  not to the shape or label printed on the plastic enclosure.
</p>
<p>
  This is why VID/PID information is useful for identification and
  correlation, but should not be treated as proof that a device is genuine
  or trustworthy.
</p>
<hr>
<h3>4. The Attack Tool: USB Rubber Ducky</h3>
<p>
  The USB Rubber Ducky is a well-known programmable USB device designed to
  present itself as a HID keyboard. Instead of behaving like an ordinary
  storage device, it can send preprogrammed keystrokes to a connected
  computer.
</p>
<p>
  The security issue is not that a keyboard is inherently malicious. The
  problem is that a computer normally accepts keyboard input as a legitimate
  way for a user to interact with it. A programmable HID device can automate
  that input at a speed and consistency that would be difficult for a person
  to reproduce manually.
</p>
<p>
  Depending on the logged-in user's permissions and the actions accepted by
  the operating system, keyboard input may open applications, enter
  commands, or interact with files and settings. HID injection does not
  automatically grant administrator privileges; the permissions of the
  account and any security controls still matter.
</p>
<table>
  <tr>
    <td width="62%" valign="top">
      <strong>Why it matters to this investigation</strong>
      <p>
        CASE-001 examines a suspected USB device whose apparent purpose may
        not describe every function it exposes. The investigation will
        determine whether Windows recognized a HID interface, what activity
        followed, and whether that activity can be linked to processes,
        files, configuration changes, or network communication.
      </p>
    </td>
    <td width="38%" align="center" valign="middle">
      <img src="assets/rubber_ducky.png" width="100%" alt="USB Rubber Ducky device">
      <sub>PROGRAMMABLE HID DEVICE</sub>
    </td>
  </tr>
</table>
<hr>
<h3>5. A Different Kind of Deception: Fake Storage Capacity</h3>
<p>
  Not every USB deception involves keyboard input. Some counterfeit flash
  drives and memory cards use modified controller firmware to report a
  storage capacity that is larger than the physical flash memory actually
  available.
</p>
<p>
  For example, a card may report a capacity of <strong>64 GB</strong> to the
  operating system even though it contains only <strong>8 GB</strong> of
  usable flash memory. The computer may display the advertised capacity,
  but data written beyond the real physical capacity may overwrite earlier
  data or become corrupted.
</p>
<p>
  The operating system relies on the capacity information reported by the
  storage device. A displayed capacity is therefore not, by itself, proof
  that the physical storage can safely hold that amount of data.
</p>
<p>
  This example demonstrates a broader lesson: the host often has to rely on
  information supplied by the connected device. Device-reported information
  should be validated when authenticity and reliability matter.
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
      <img src="assets/serial_db9.gif"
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
      <img src="assets/parallel_printer.gif"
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
      <img src="assets/ps2.gif"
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
      <img src="assets/usb_a.gif"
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
      <img src="assets/usb_micro.gif"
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
      <img src="assets/usb_c.gif"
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

<h3>5.1 Plug and Play: Why USB Devices Are Recognized Automatically</h3>
<p>
  Plug and Play (PnP) is a broader hardware and operating-system approach,
  not a feature invented by USB. It was developed as an industry effort to
  reduce manual hardware configuration. Microsoft provided major Plug and
  Play support in Windows 95, while USB was designed to support hot-plugging
  and standardized device discovery.
</p>
<p>
  When a USB device is connected, the host detects it, enumerates it, reads
  its descriptors, and passes the resulting device information into the
  operating system's Plug and Play system. Windows then attempts to match
  the device with an appropriate driver.
</p>
<p>
  This is why many peripherals work shortly after being connected without
  the user manually configuring hardware resources. The convenience comes
  from a coordinated process involving the USB standard, device firmware,
  host controller, operating system, and drivers.
</p>
<p>
  Automatic recognition is not the same as a security approval. Plug and
  Play is designed to identify and configure hardware; it does not prove
  that the device is safe.
</p>
<hr>
<h3>6. How USB Became a Security Concern</h3>
<p>
  As USB became common, it also became an attractive attack surface. The
  risks expanded beyond infected files on removable storage. Research
  demonstrated that a device could impersonate another peripheral, exploit
  weaknesses in device handling, or target the host during the process of
  initialization.
</p>
<h4>6.1 BadUSB and Device Impersonation</h4>
<p>
  BadUSB research showed that programmable USB firmware could be altered
  to make a device present unexpected functions. Depending on its hardware,
  a compromised device might expose itself as a keyboard, network interface,
  or another peripheral rather than behaving as the user expects.
</p>
<p>
  This highlighted a limitation of relying only on file scanning: a device
  may expose a non-storage interface, and some risks occur before a user
  opens a file.
</p>
<h4>6.2 USB2Shell — A Vulnerability During Device Initialization</h4>
<p>
  USB2Shell (CVE-2026-98232) is a Linux kernel vulnerability involving the
  SCSI storage-device probing process. A specially crafted USB storage
  device could provide malformed information that reached vulnerable
  kernel code during automatic device scanning.
</p>
<p>
  The important point is that the vulnerable processing could occur during
  device initialization, before a user opened a file or mounted a filesystem.
  The issue was in how the kernel handled device-provided length information,
  not in a malicious document or executable stored on the drive.
</p>
<p>
  The vulnerability was fixed in the Linux kernel. It demonstrates why
  operating-system updates and careful handling of untrusted hardware matter:
  the device-to-host communication itself can be an attack surface.
</p>
<h4>6.3 PlayStation 3 USB Exploit — PSJailbreak</h4>
<p>
  In 2010, the PSJailbreak USB dongle demonstrated that malformed USB
  descriptors could be used against a weakness in the PlayStation 3's USB
  device-handling code. The dongle presented itself as a USB hub and used
  a carefully arranged sequence of device information to trigger a
  heap-based memory corruption vulnerability.
</p>
<p>
  The vulnerability allowed code to execute with kernel-level privileges
  on affected consoles. Developers reverse-engineered the device and
  released PSGroove, an open-source reimplementation that helped explain
  the technique. Sony addressed the vulnerability in later system
  software, including firmware version 3.42.
</p>
<p>
  The significance is that USB descriptors, which are normally used to
  describe a device, were part of the input processed by privileged system
  code. A flaw in that parsing process could therefore have consequences
  beyond the USB device itself.
</p>
<p>
  Kernel-level code execution can enable highly privileged inspection and
  debugging. However, the initial USB vulnerability should not be confused
  with a universal ability to dump all system RAM: memory acquisition
  depends on the additional code, privileges, and tools available after
  access is obtained.
</p>
<hr>
<h3>7. What Modern USB Security Tries to Control</h3>
<p>
  Modern security controls address different stages of the connection and
  use of a USB device. No single antivirus scan can prevent every type of
  USB-related threat.
</p>
<ul>
  <li><strong>Device control:</strong> allow, block, or restrict devices based on policy and identity information.</li>
  <li><strong>Removable-media scanning:</strong> inspect accessible files for known or suspicious content.</li>
  <li><strong>Endpoint monitoring:</strong> record device connections, process activity, file operations, and other system events.</li>
  <li><strong>Application control:</strong> restrict which programs may run, regardless of where a file came from.</li>
  <li><strong>Isolation and controlled transfer:</strong> inspect untrusted media in a separate environment before transferring approved files.</li>
  <li><strong>Operating-system updates:</strong> correct vulnerabilities in USB, storage, and device-driver code.</li>
</ul>
<p>
  A drive letter is not a security badge. Windows assigns a drive letter as
  part of its volume-management and mounting process. It does not prove that
  the device or its contents passed a security inspection. Likewise,
  blocking a storage volume does not necessarily prevent every other USB
  interface from being enumerated.
</p>
<hr>
<h2>THE CASE INVESTIGATION</h2>
<p>
  The technical background above explains why a suspicious USB device must
  be examined as both a physical peripheral and a source of operating-system
  activity. The investigation now moves from general concepts to evidence
  collected from the controlled incident environment.
</p>
<h3>8. Investigation Roadmap</h3>
<p>
  The investigation will follow the timeline of the incident. Each conclusion
  must be supported by one or more artifacts, and uncertain findings must
  remain clearly labelled as hypotheses.
</p>
<table>
  <tr>
    <th>Stage</th>
    <th>Question</th>
    <th>Evidence to examine</th>
  </tr>
  <tr>
    <td><strong>01 — Device Connection</strong></td>
    <td>When was the USB device connected, and how did Windows identify it?</td>
    <td>SetupAPI logs, USB registry keys, Plug and Play events, device instance paths.</td>
  </tr>
  <tr>
    <td><strong>02 — Interface Identification</strong></td>
    <td>Which interfaces did the device expose?</td>
    <td>USB descriptors, VID/PID, interface class, Device Manager records, USB tree information.</td>
  </tr>
  <tr>
    <td><strong>03 — Process Execution</strong></td>
    <td>What ran after the connection, and what launched it?</td>
    <td>Process-creation logs, Prefetch, Amcache, BAM, UserAssist, PowerShell logs, available memory evidence.</td>
  </tr>
  <tr>
    <td><strong>04 — Code and Command Analysis</strong></td>
    <td>What did the executed commands or scripts attempt to do?</td>
    <td>Recovered scripts, command history where available, process relationships, file hashes, execution traces.</td>
  </tr>
  <tr>
    <td><strong>05 — File Activity</strong></td>
    <td>Which files were accessed, created, staged, changed, or deleted?</td>
    <td>$MFT, USN Journal, LNK files, Jump Lists, Recycle Bin, file-system timestamps.</td>
  </tr>
  <tr>
    <td><strong>06 — Persistence</strong></td>
    <td>Did the activity attempt to survive a restart or user logoff?</td>
    <td>Run keys, Startup folders, scheduled tasks, services, and other relevant configuration artifacts.</td>
  </tr>
  <tr>
    <td><strong>07 — Network Activity</strong></td>
    <td>Did the workstation communicate with another system?</td>
    <td>Packet captures, DNS records, firewall logs, Sysmon network events, SRUM, and relevant application logs.</td>
  </tr>
  <tr>
    <td><strong>08 — Findings and Evidence Submission</strong></td>
    <td>Can the findings be documented and independently reviewed?</td>
    <td>Evidence register, original files, screenshots, hashes, acquisition notes, and investigator conclusions.</td>
  </tr>
</table>
<h3>9. Establishing When the USB Was Connected</h3>
<p>
  The first technical question is when the device appeared on the workstation.
  We will correlate several Windows artifacts rather than rely on one timestamp.
</p>
<ul>
  <li><strong>SetupAPI device installation log:</strong> <code>C:\Windows\INF\setupapi.dev.log</code> can record device installation and driver-selection activity.</li>
  <li><strong>USB registry records:</strong> keys under <code>HKLM\SYSTEM\CurrentControlSet\Enum\USB</code> and <code>USBSTOR</code> can retain device and instance information.</li>
  <li><strong>Mounted volume records:</strong> locations such as <code>MountedDevices</code> and user-specific <code>MountPoints2</code> can help correlate storage devices and volumes.</li>
  <li><strong>Windows event logs:</strong> Kernel-PnP, DriverFrameworks, DeviceSetupManager, and related logs may record connection, configuration, or driver events depending on logging configuration and Windows version.</li>
</ul>
<p>
  We will compare device identifiers, serial numbers where present, volume
  information, and timestamps. A registry entry may show that a device was
  known to the system, but it does not always prove the exact time of every
  connection.
</p>
<h3>10. Finding and Understanding Executed Code</h3>
<p>
  Once the connection timeline is established, we will examine what happened
  next. The goal is to identify the process, its parent process, the account
  context, the commands or scripts involved, and the actions they attempted.
</p>
<p>
  Potential evidence includes Windows Security process-creation events
  (if auditing was enabled), Sysmon process events (if Sysmon was installed
  and configured), Prefetch, Amcache, BAM, UserAssist, and PowerShell
  Operational logs. PowerShell script-block logging may provide additional
  detail when it was enabled before the incident.
</p>
<p>
  Command Prompt does not automatically preserve a complete command history
  in a central forensic log. PowerShell may retain PSReadLine history for a
  user, but that history is not a complete record of every command executed.
  We will not assume that a missing history file means no commands ran.
</p>
<p>
  Recovered scripts and command lines will be examined as evidence, not
  executed on the investigator's workstation. We will map their behavior:
  what processes they start, what files they reference, what locations they
  change, and whether they attempt network communication.
</p>
<h3>11. Tracing File Operations and Deletion</h3>
<p>
  After understanding the code, we will follow the files it interacted with.
  The analysis will look for files created, copied, renamed, archived,
  modified, or deleted.
</p>
<ul>
  <li><strong>$MFT:</strong> file-system metadata that can help identify file records and timestamp information.</li>
  <li><strong>USN Change Journal:</strong> records file-system change activity when the journal is available and relevant records remain.</li>
  <li><strong>Prefetch and Amcache:</strong> may help establish program execution and related file information.</li>
  <li><strong>LNK files and Jump Lists:</strong> can provide evidence of user interaction with files and locations.</li>
  <li><strong>Recycle Bin and unallocated space:</strong> may contain recoverable traces of deleted material, depending on what has been overwritten.</li>
</ul>
<p>
  File timestamps and isolated artifacts can be misleading. We will correlate
  multiple records and distinguish evidence of access from evidence of
  execution, copying, or successful data transfer.
</p>
<h3>12. Checking for Persistence</h3>
<p>
  We will determine whether the activity attempted to remain on the workstation
  after a restart or user logoff. Areas of interest include Registry
  <code>Run</code> and <code>RunOnce</code> entries, Startup folders,
  scheduled tasks, services, and other Windows mechanisms supported by
  the evidence.
</p>
<p>
  Finding an entry does not automatically prove it was malicious or
  successfully executed. We will record its path, creation or modification
  context, referenced file, associated account, and any supporting execution
  evidence.
</p>
<h3>13. Examining Network Activity</h3>
<p>
  If the simulated activity attempts to communicate with another system,
  we will determine the destination, protocol, timing, and observable data.
  The lab will use an isolated network and controlled endpoints so that
  traffic remains inside the training environment.
</p>
<p>
  Evidence may include packet captures, DNS activity, Windows Firewall
  logs, Sysmon network-connection events when configured, SRUM records,
  and application logs. A connection attempt does not by itself prove that
  data was successfully transferred.
</p>
<h3>14. Memory Evidence</h3>
<p>
  A memory image can help identify running processes, loaded modules,
  network connections, command content, and other volatile information.
  However, RAM is volatile: a memory dump must be acquired while the
  relevant system state is still available. A disk image acquired after
  shutdown cannot recreate the complete contents of physical memory.
</p>
<p>
  If the lab scenario includes a memory acquisition, we will document when
  it was captured, which tool was used, and how its integrity was verified.
  Memory analysis will complement, not replace, disk and event-log analysis.
</p>
<hr>
<h2>THE FORENSIC EVIDENCE SUBMISSION PORTAL</h2>
<p>
  The final stage will be a small evidence-submission website for the
  investigator. It will provide a structured way to register findings and
  attach supporting material throughout the investigation.
</p>
<p>
  Each evidence record will include an evidence ID, description, evidence
  category, source system, collection date and time, collector, acquisition
  method, SHA-256 hash where applicable, and investigator notes.
</p>
<p>
  The portal will support screenshots and relevant exported artifacts.
  Original forensic images and large raw dumps will remain preserved as
  original evidence files; the portal can store their metadata, hashes,
  and controlled references rather than treating a browser upload as a
  substitute for proper forensic acquisition.
</p>
<p>
  The portal is an evidence register and reporting interface. It will not
  silently modify original evidence, and it will distinguish original
  evidence from working copies, screenshots, and derived analysis results.
  We will also document transfers and access so that the evidence history
  can be reviewed.
</p>
<h3>15. Final Investigative Objective</h3>
<p>
  By the end of TRACE, the investigator should be able to reconstruct the
  incident as a supported timeline: when the device was connected, how
  Windows identified it, what processes ran, what files and system settings
  were affected, whether network communication occurred, and what evidence
  supports each conclusion.
</p>
<p>
  The final report will separate verified facts, reasonable interpretations,
  and unresolved questions. The objective is not to assume what happened
  because a USB device was present, but to follow the evidence and establish
  what can actually be demonstrated.
</p>
<hr>
<h2>REFERENCES</h2>
<ul>
  <li><a href="https://usb.org/documents">USB-IF specifications and documents</a></li>
  <li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-device-and-driver-installation">Microsoft: Device and driver installation overview</a></li>
  <li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-device-descriptors">Microsoft: USB device descriptors</a></li>
  <li><a href="https://usb2shell.com/">USB2Shell — CVE-2026-98232 research and references</a></li>
  <li><a href="https://www.psdevwiki.com/ps3/PSJailbreak_Exploit_Payload_Reverse_Engineering">PSJailbreak exploit payload reverse engineering</a></li>
  <li><a href="https://github.com/psgroove/psgroove">PSGroove source repository</a></li>
</ul>
