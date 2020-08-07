In the below, "content" includes compiled and running software and production media files. "Source files" includes source code and original/source/master media files, for example Final Cut edit files.

# Delivery and ownership

||Solution specification                                                                                                                                                                                     |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Content shall be delivered to ACMI in source code/source files form for future modification (exception: artworks).                                                                                         |MUST    |                           |                 |
|2     |Content shall not rely on 3rd party digital rights management.                                                                                                                                             |MUST    |                           |                 |
|3     |Content shall not require a person to onboard visitors, without ACMI's express agreement in writing.                                                                                                       |MUST    |                           |                 |
|4     |Content shall be licensed to ACMI in a way that permits modification and reuse in perpetuity.                                                                                                              |SHOULD  |                           |                 |
|5     |Content shall be delivered in a way that reasonably allows ACMI to build and deploy the code for at least the life span of the project.                                                                    |SHOULD  |                           |                 |
|6     |Content shall be delivered to an ACMI Github repository.                                                                                                                                                   |SHOULD  |                           |                 |
|7     |Content shall use ACMI's preferred tools, if suitable (see below).                                                                                                                                         |SHOULD  |                           |                 |
|8     |Content shall be deployable as a functioning device or service on both a staging network and production/exhibition network.                                                                                |COULD   |                           |                 |

# Our preferred tools

OS:

* Windows (Currently we prefer Windows due to the breadth of skills on staff and tools for management)
* Linux
* Mac

Code stack:

* Python
* Javascript
* Unity
* OpenFrameworks
* Max

Deployment:

* Azure
* Kubernetes
* Docker

Message brokering:

* RabbitMQ

Monitoring:

* Prometheus
* NetIQ

Control:

* Nodel

Error logging:

* Sentry

# Accessibility, performance, consistency and quality of experience

||Solution specification                                                                                                                                                                                     |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Content shall undergo user testing during the development phase.                                                                                                                                           |MUST    |                           |                 |
|2     |Content shall revert to a usable initial state after an idle time.                                                                                                                                         |MUST    |                           |                 |
|3     |Content shall be able to handle the anticipated in-gallery user traffic.                                                                                                                                   |MUST    |                           |                 |
|4     |Content shall play with smooth frame rates.                                                                                                                                                                |MUST    |                           |                 |
|5     |Content shall erase cached material at the same rate as it is created, so that disk space is never fully used.                                                                                             |MUST    |                           |                 |
|6     |Content shall have an attractor state.                                                                                                                                                                     |SHOULD  |                           |                 |
|7     |Content shall have built in tutorials or instructions, especially if the work is relatively complex.                                                                                                       |SHOULD  |                           |                 |
|8     |Content shall be load-tested to ensure it is able to performantly handle high user traffic loads.                                                                                                          |SHOULD  |                           |                 |
|9     |Content shall not require visitors to be able to see or hear in fine detail, or to see and hear.                                                                                                           |SHOULD  |                           |                 |
|10    |Content shall supply UI using a system that supports screen-readability.                                                                                                                                   |SHOULD  |                           |                 |
|11    |Content shall support resizing fonts for readability, and use a minimum of 18pt fonts.                                                                                                                     |SHOULD  |                           |                 |
|12    |Content shall support the use of user-worn hearing augmentation devices such as hearing loops.                                                                                                             |SHOULD  |                           |                 |
|13    |Content shall provide captions.                                                                                                                                                                            |SHOULD  |                           |                 |
|14    |Content shall use a UI that complies with the UI kit supplied by ACMI. Key UI design and branding elements such as text content, logos, background graphics and colours should be able to be changed without extensive developer time required, for example by using a supplied CSS file.|SHOULD  |                           |                 |
|15    |Content shall provide friendly error states for user interaction errors and system errors.                                                                                                                 |SHOULD  |                           |                 |
|16    |Content shall provide accessibility content to XOS using an API for distribution to user's own devices.                                                                                                    |COULD   |                           |                 |

# Robustness, control and security

NB we will endeavour to customise the operating system installation to minimise issues when being presented to the public.

||Solution specification                                                                                                                                         |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Content shall run robustly, i.e. not buggy, no memory leaks, able to run for days on end with no deterioration or demand to equipment exceeding specifications.|MUST    |                           |                 |
|2     |Content shall, after computer startup (and power cut) require no staff intervention. Essentially, automatically become ready for the visitor experience.       |MUST    |                           |                 |
|3     |Content shall automatically run full screen.                                                                                                                   |MUST    |                           |                 |
|4     |Content shall not have exit or quit options available to the public.                                                                                           |MUST    |                           |                 |
|5     |Content shall provide exit or quit options available to staff.                                                                                                 |MUST    |                           |                 |
|6     |Content shall allow remote management by ACMI via login.                                                                                                       |MUST    |                           |                 |
|7     |Content shall be modifiable with affordable and accessible tools.                                                                                              |SHOULD  |                           |                 |
|8     |Content shall run on a non-administrative local user account.                                                                                                  |SHOULD  |                           |                 |
|9     |Content shall support LDAP authentication using ACMI's domain controller, where authentication is required for content that will be administered by staff.     |SHOULD  |                           |                 |
|10    |Content shall use token-based authentication when communicating with ACMI APIs.                                                                                |SHOULD  |                           |                 |
|11    |Content shall work without access to Wifi or the Internet for at least 24 hours.                                                                               |SHOULD  |                           |                 |

# Software quality and longevity

||Solution specification       |Priority|Complies Y/N/na/partial/tbc                  |Supplier Comments|
|------|-----------------------------|--------|---------------------------------------------|-----------------|
|1     |Software shall include automated tests for all bespoke functionality, and must report code coverage.|MUST    |                                             |                 |
|2     |Software shall include integration tests covering all major user functionality.|MUST    |                                             |                 |
|3     |Software shall have no security vulnerabilities present in any dependencies after a security scan, at time of project delivery.|MUST    |                                             |                 |
|4     |Software shall not use obsolescent software frameworks such as Adobe Flash.|MUST    |                                             |                 |
|5     |Software shall pass linting with a well-recognised linter for the language being used.|SHOULD  |                                             |                 |
|6     |Content shall minimise proprietary file formats.|SHOULD  |                                             |                 |
|7     |Software shall minimise annual license fees.|SHOULD  |                                             |                 |
|8     |The system will be built to anticipate the need for progressive upgrades.|SHOULD  |                                             |                 |
|9     |Content shall run on the current version of enterprise-grade OSes, such as Windows 10 Pro.|SHOULD  |                                             |                 |
|10    |Content shall work in a variety of modern browsers, if browser-based.|SHOULD  |                                             |                 |
|11    |Content shall only use versions of frameworks and languages that have at least 2 years of LTS (long-term support) from date of project delivery.|SHOULD  |                                             |                 |
|12    |Content shall be iteratively delivered and be reviewed by ACMI (including code review) at each delivery.|SHOULD  |                                             |                 |

# XOS Integration

||Solution specification       |Priority|Complies Y/N/na/partial/tbc                  |Supplier Comments|
|------|-----------------------------|--------|---------------------------------------------|-----------------|
|1     |XOS-integrated content shall receive incoming lens tap events from an NFC reader supplied by ACMI.  X|MUST    |                                             |                 |
|2     |XOS-integrated content shall forward this tap event with attached metadata to a messaging queue device provided by ACMI and according to the XOS API specification within 1 second.|MUST    |                                             |                 |
|3     |Files produced as part of the interactive experience shall be stored in infrastructure nominated and/or supplied by ACMI.|SHOULD  |                                             |                 |
|4     |Files produced as part of the interactive experience shall be stored locally on the system and then asynchronously processed and published to a media endpoint on the infrastructure.|SHOULD  |                                             |                 |
|5     |Files produced as part of the interactive experience shall be available on the media endpoint within 2 minutes of completion of visitor interaction.|SHOULD  |                                             |                 |

# Collaboration and documentation

||Solution specification                                                                                                                                                                                                    |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Suppliers shall provide a ticketing system that ACMI can use to register system support issues during the development and support phases.                                                                                 |SHOULD  |                           |                 |
|2     |Suppliers shall deliver content iteratively in sprints of a negotiated length.                                                                                                                                            |SHOULD  |                           |                 |
|3     |Sprints shall conclude with developers showcasing new functionality and ACMI performing code reviews against the code.                                                                                                    |COULD   |                           |                 |
|4     |Software documentation shall cover all classes and functions in the code according to a code documentation standard that allows for automatically generating code documentation, such as docstrings and Sphinx for Python.|SHOULD  |                           |                 |

# Monitoring and control

||Solution specification                                                                                                                                                                                                                                      |Priority|Complies Y/N/na/partial/tbc|Supplier Comments|
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|-----------------|
|1     |Works shall report events to an analytics provider such as Prometheus or other tools used by ACMI.                                                                                                                                                          |MUST    |                           |                 |
|2     |Works shall allow for integration with ACMI's tools for remote control of power, display and audio.                                                                                                                                                         |MUST    |                           |                 |
|3     |Works shall allow for remote monitoring of CPU performance, uptime and other device metrics with a monitoring tool.                                                                                                                                         |MUST    |                           |                 |
|4     |Works shall report errors and crashes to an error handling tool such as Sentry.                                                                                                                                                                             |MUST    |                           |                 |
|5     |Works shall include diagnostic tools to allow for turning off components whilst maintaining the operation of the work (this might be temporary in the event of testing for issues via elimination or medium term while waiting for a replacement component).|COULD   |                           |                 |
|6     |Works shall include diagnostic tools to allow ACMI staff to edit or remove inappropriate content.                                                                                                                                                           |COULD   |                           |                 |

