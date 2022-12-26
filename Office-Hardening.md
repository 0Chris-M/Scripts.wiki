Hello there traveller =D
<br>Welcome to the Office Hardening PowerShell scripts wiki.

Here you can find relevant guidance for scripts located within the Office Hardening repo:
<br>https://github.com/0Chris-M/Scripts/tree/main/PowerShell/Securing%20Environments/Office%20Hardening

Feel free to message me or open issues should you run into problems or need a hand with anything.

Descriptions for relevant registry keys affected by each script can be found here:
[Office_Hardening_Registry-keys.pdf](https://github.com/0Chris-M/Scripts/files/10304891/Office_Hardening_Registry-keys.pdf)


### Overview
Workstations are often targeted by adversaries using malicious websites, emails, or removable media in an attempt to
compromise enterprise environments, extract sensitive information, and/or cause negative outcomes to enterprise
environments. Hardening applications on workstations is an important part of reducing this risk. This document provides best
practice guidelines on hardening Microsoft Office environments.

**PLEASE NOTE** - The names and locations of settings used in this document are for: Microsoft 365 Apps for Enterprise/Business, Office LTSC 2021, Office 2019, and Office 2016. Versions prior to Office 2016 are not covered by the security controls outlined within this document. Should you have
earlier versions of Office it is advisable to upgrade, as versions prior to 2016 have reached End of Life, are no longer
supported by Microsoft, and will no longer receive security updates.<br><br>


#### DISABLE ALL MACROS
**PowerShell Script**: Office-Macros_Disable_All.ps1<br>
**Description**: Office Macros are disabled for all users that do not have a demonstrated business requirement.<br>

*This script functions by iterating through each user account SID within Windows Registry on an asset and
applies the Registry Key entries / values to each user account. This can be run on an appropriate schedule,
ideally each morning, to ensure any new user accounts that have been added to an asset will receive the policy
and be protected.*
*It applies to the entire Microsoft Office suite, including Microsoft Word, Microsoft Excel, Microsoft
PowerPoint, Microsoft Access, Microsoft Publisher, Microsoft Project, Microsoft Outlook, and Microsoft Visio.*<br><br>


#### MACROS ARE SECURELY ENABLED FOR REQUIRED USERS ONLY
**PowerShell Script**: Office-Macros_Securely_Enable.ps1<br>
**Description**: Office Macros are disabled for all users that do not have a demonstrated business requirement.<br>

*This option offers an enhanced lockdown approach to Office Macros hardening. This is accomplished using
a function known as Trusted Locations, which enables macros to automatically execute when an Office file is opened
from a Trusted Location. The use of trusted locations, when implemented in a controlled manner, can allow
organisations to appropriately balance both their business and security requirements. As such, this script is intended
only for users who have a demonstrated business requirement for the Enablement and Use of Microsoft Office Macros.
The above-mentioned Trusted Location(s) will be set as a Network File Share UNC path, which is where the Macros
Embedded Office documents reside. Please ensure that the location is secured, with only appropriate user permissions
to add document/files.*

*This script functions by iterating through each user account SID within Windows Registry on an asset and
applies the Registry Key entries / values to each user account. This can be run on an appropriate schedule,
ideally each morning, to ensure any new user accounts that have been added to an asset will receive the policy
and be protected.*

*The Trusted Location feature will only apply to Microsoft Office applications that require macros, such as Word
and Excel, and effectively disables macros in all other Office applications. Please let us know which applications
will require Macros enabled, and which applications should have macros disabled.
Up to 20 Trusted Locations can be defined. Please let us know how many Shared Network Paths are currently
in use for Macros Enabled documents and provide us with their UNC path(s) so we can define them within the
script.*<br><br>


#### MICROSOFT OFFICE ENVIRONMENT HARDENING
**PowerShell Script**: Office_Hardening.ps1<br>
**Description**: This script implements several strategies to reduce the Attack Surface of Microsoft Office environments. Designed
to combat the risk of Threat Actors exploiting legitimate functionality in Microsoft Office applications, this script covers the
following:<br>

- Disables ActiveX controls in all Office applications.
  - *ActiveX controls are small building blocks that create applications that work over the Internet through Web
browsers. Office applications let you use ActiveX controls to improve some documents. However, ActiveX
controls can have unrestricted access to your computer and therefore can access your local file system. Should
a Threat Actor be able to exploit Office ActiveX functionality, the damage may be significant.*
- Disables Dynamic Data Exchange (DDE) functionality in all Office applications.
  - *Dynamic Data Exchange (DDE) is a protocol used for transferring data between applications. For example,
using external data sources to automatically update content in Microsoft Excel spreadsheets. Unfortunately,
adversaries can use DDE functionality, and other methods of loading external content, for malicious purposes.*
- Blocks activation of Object Linking and Embedding (OLE) components in all Office applications.
  - *Object Linking and Embedding (OLE) packages allow for content from other applications to be embedded into
Microsoft Office applications. Unfortunately, like Microsoft Office macros, Threat Actors can use OLE packages
to execute Arbitrary Code which could potentially compromise enterprise environments or otherwise cause
malicious outcomes.*
- Disables Add-ins in all Office applications.
  - *Add-ins to Office applications can impose security risks, both directly and indirectly. As such, their use has been
restricted in Excel, Project, PowerPoint, Visio, Word, Access, Publisher, and OneNote.*
- Disables running of external programs in Microsoft PowerPoint
  - *Microsoft PowerPoint offers the ability to assign the ‘Run Program’ functionality to action buttons. In doing so,
clicking on an action button would automatically execute the assigned program. This functionality could be
leveraged by an adversary to execute a malicious program or leverage other legitimate programs to further a
targeted cyber intrusion.*
- Implements verifications to check that MIME type matches Excel file extension.
  - *Extension Hardening mitigates a number of scenarios whereby an adversary would deceive users into opening
malicious Microsoft Excel files. By default, users will be warned when file content or MIME type doesn’t match
the file extension; however, users can still allow such files to open. As such, it is important that only Microsoft
Excel files that pass integrity checks are allowed to be opened.*
- Enforces conformity to standard Microsoft Office File Formats.
  - *Office File Validation (OFV) checks that the format of a Microsoft Office file conforms to an expected standard.
Those that do not pass verification will be opened in an enforced read-only state*