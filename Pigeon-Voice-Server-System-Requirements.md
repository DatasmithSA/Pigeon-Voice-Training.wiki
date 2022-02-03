In order to install and run the Pigeon Voice Server, the following minimum system requirements need to met:

* **Hardware Requirements:**

  - Hard Disk Space: 40GB (minimum) / 120GB (recommended)
  - RAM (minimum): 4GB DDR (minimum) / 8GB (or better recommended)
  - CPU: Intel i5 or i7 (quad core), 2.5GHz (or better)

* **Software Requirements:**

  - Microsoft Windows Server 2008 (32/64-bit) or 2012 (64-bit) (or better)
  - Microsoft .NET Framework 4.5
    - [Download Microsoft .NET Framework 4.5](https://www.microsoft.com/en-za/download/details.aspx?id=30653)
  - Microsoft SQL Server 2008, 2012 or 2014 (or better): 
    - [Download Microsoft SQL Server 2012 Express](https://www.microsoft.com/en-za/download/details.aspx?id=29062)

* **Network Requirements:**

  - Default Ports (can be edited/configured using the Pigeon Voice Manager):
    - 80 (incoming): HTTP REST Service Port
    - 15008 (incoming): TCP/IP LUT Port
    - 15009 (incoming): TCP/IP ODR Port
    - SMTP Ports: 
      - 25 (outgoing): Exchange SMTP Server Port (if using Microsoft Exchange for emails notifications)
      - 587 (outgoing): GMail SMTP Server Port (if using GMail for GMail notifications)