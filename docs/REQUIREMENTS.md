# **Game Jam Room Information** **and Remote Monitoring System**

Functional Requirements Specification

| VERSION / DATE | 1.0  /  29 October 2026 |
| :---- | :---- |
| **PROJECT CONTEXT** | **University of Tartu Game Jam events** |

## **Purpose and background**

During game jam events, announcements, deadlines, QR codes, and sponsor media are presented on classroom projectors. The current workflow requires manual updates and physical checks of individual room computers. The proposed system is intended to centralize content administration and provide remote visibility into presentation-client status while keeping room computers awake during use.

## **Document scope**

This document defines the functional behavior expected from the administrator interface, central service, and presentation clients. The requirements are a proposed baseline for thesis implementation and must be validated with the game jam organizers before development. Performance targets, security attributes, and platform constraints should be specified separately as non-functional requirements.

## **Intended users and components**

| Administrator | An event organizer who maintains rooms, publishes content, triggers alerts, and checks client status. |
| :---- | :---- |
| **Presentation client** | Software running on a classroom computer that renders content and reports its current state. |
| **Central service** | The shared backend that stores configuration and coordinates content updates and status reporting. |

# **1\. Reading this specification**

Each requirement has a unique identifier and a MoSCoW priority. “Shall” specifies an observable system behavior; the verification statement describes a possible acceptance test, not a complete test procedure.

| MUST | Essential functionality for the first usable prototype and real-event trial. |
| :---- | :---- |
| **SHOULD** | Important functionality planned after the core path is reliable, subject to thesis scope. |
| **COULD** | Optional extensions to implement if time and external dependencies permit. |

**Requirements at a glance**

**29 functional requirements  •  17 Must  •  7 Should  •  5 Could**

# **2\. Functional requirements catalogue**

The following requirements are grouped by system capability. “Verification” denotes the minimum expected observation during review or testing.

## **2.1  Room & access management**

| ID | REQUIREMENT AND VERIFICATION | PRIORITY |
| :---- | :---- | :---- |
| **FR-01** | **Administrator authentication** The system shall provide a login mechanism that restricts access to the administration interface to authenticated administrators. **Verification**  An unauthenticated user cannot access administrative actions; an administrator can sign in and access the dashboard. | **MUST** |
| **FR-02** | **Room management** The system shall allow an administrator to create, rename, edit, and remove rooms in the management interface. **Verification**  The room list reflects a newly added room, edited room details, and the removal of a room. | **MUST** |
| **FR-03** | **Room-to-client association** The system shall allow an administrator to associate a room with the presentation client running on that room’s computer. **Verification**  After registration, a client appears under the assigned room and reports its state to that room. | **MUST** |
| **FR-04** | **Centralized room administration** The system shall allow an administrator to manage the presentation content and view the configuration of all registered rooms from one interface. **Verification**  An administrator can locate and manage two or more different rooms without accessing their computers directly. | **MUST** |

## **2.2  Content management & presentation**

| ID | REQUIREMENT AND VERIFICATION | PRIORITY |
| :---- | :---- | :---- |
| **FR-05** | **Text announcements** The system shall allow an administrator to create, edit, publish, and delete text announcements intended for room displays. **Verification**  A published announcement is shown on an assigned display; edits and deletion are reflected after synchronization. | **MUST** |
| **FR-06** | **Image, video, and audio assets** The system shall allow an administrator to upload, manage, and remove image, video, and audio files used in presentations. **Verification**  Supported sample files can be added, selected for presentation, played or displayed, and removed from the content library. | **MUST** |
| **FR-07** | **Deadlines and countdowns** The system shall support publishing event deadlines and displaying the remaining time until each deadline. **Verification**  An administrator sets a future deadline; a presentation shows the correct deadline and a decreasing countdown. | **SHOULD** |
| **FR-08** | **Links and QR codes** The system shall allow an administrator to enter a web address and present a corresponding QR code on room displays. **Verification**  A displayed QR code can be scanned and resolves to the configured URL. | **MUST** |
| **FR-09** | **Automated content rotation** The presentation client shall automatically cycle through assigned content items without requiring manual interaction. **Verification**  With multiple items assigned, the presentation advances through them automatically. | **MUST** |
| **FR-10** | **Presentation order and duration** The system shall allow an administrator to define the order of presentation items and the display duration of time-based items. **Verification**  The client presents items in the configured order and applies the configured duration where applicable. | **SHOULD** |
| **FR-11** | **Room-specific targeting** The system shall allow an administrator to publish a content item to all rooms or a selected subset of rooms. **Verification**  A targeted item appears in selected rooms and does not appear in non-selected rooms. | **MUST** |
| **FR-12** | **Remote content editing** The system shall allow an administrator to change published content remotely without physically accessing the room computers. **Verification**  An administrator updates a message from a separate device and the room displays the revised version. | **MUST** |
| **FR-13** | **Automatic content synchronization** The presentation client shall retrieve or receive content changes from the central system and update its presentation without manual refresh. **Verification**  After an administrator publishes a change, an online client adopts the update automatically. | **MUST** |

## **2.3  Audio alerts & scheduling**

| ID | REQUIREMENT AND VERIFICATION | PRIORITY |
| :---- | :---- | :---- |
| **FR-14** | **Audio alerts** The system shall allow an administrator to initiate an audio alert that plays through the selected room computer’s audio output. **Verification**  A triggered alert is audible on a test client with an operational audio output. | **MUST** |
| **FR-15** | **Alert targeting** The system shall allow an administrator to send an audio alert to every registered room or only specified rooms. **Verification**  An alert is played in targeted rooms and not in untargeted rooms. | **MUST** |
| **FR-16** | **Scheduled announcements and alerts** The system shall allow an administrator to schedule the publication of announcements or the playback of audio alerts for a specified date and time. **Verification**  A scheduled action executes at its configured time during a controlled test. | **SHOULD** |
| **FR-17** | **Content visibility windows** The system shall allow an administrator to configure a start and end date/time for the visibility of a content item. **Verification**  The item appears during its configured window and is hidden outside that window. | **SHOULD** |

## **2.4  Monitoring & operational continuity**

| ID | REQUIREMENT AND VERIFICATION | PRIORITY |
| :---- | :---- | :---- |
| **FR-18** | **Centralized client status dashboard** The system shall provide a dashboard showing the operational state of presentation clients associated with registered rooms. **Verification**  An administrator can view the status of at least two clients side by side in one dashboard. | **MUST** |
| **FR-19** | **Online/offline indication** The system shall indicate whether each presentation client is currently connected to the central system. **Verification**  Disconnecting a test client causes its status to change to offline according to the configured detection rule. | **MUST** |
| **FR-20** | **Currently playing content** The system shall report which content item is currently being presented in each connected room. **Verification**  The item reported in the dashboard matches the item currently shown by the test client. | **MUST** |
| **FR-21** | **Sleep prevention during presentation** The presentation client shall request that the host computer remain awake and its display remain active while presentation mode is running. **Verification**  During a test exceeding the operating system’s normal idle timeout, the device stays awake while presentation mode is active. | **MUST** |
| **FR-22** | **Offline playback of cached content** The presentation client shall continue showing previously cached content when its connection to the central system is temporarily lost. **Verification**  After content is cached and the network is disconnected, the client continues playback from the local cache. | **SHOULD** |
| **FR-23** | **Automatic reconnection** The presentation client shall automatically attempt to reconnect to the central system following a network interruption and synchronize when connectivity returns. **Verification**  After a temporary disconnection, the client reconnects and receives pending updates without manual intervention. | **SHOULD** |
| **FR-24** | **Stale-client identification** The system shall identify rooms whose clients have not reported status within a configurable interval. **Verification**  A client that stops reporting for the configured interval is visibly flagged on the dashboard. | **SHOULD** |

## **2.5  Optional enhancements**

| ID | REQUIREMENT AND VERIFICATION | PRIORITY |
| :---- | :---- | :---- |
| **FR-25** | **Jamvote.ee API integration** The system shall support retrieving relevant game jam data from the jamvote.ee API, subject to the API’s available endpoints and access rules. **Verification**  A test integration retrieves an available data item and makes it usable in the administration interface. | **COULD** |
| **FR-26** | **Voting results on displays** The system shall support presenting available voting results retrieved through the Jamvote.ee integration. **Verification**  When valid results are available, a selected room display presents the retrieved results. | **COULD** |
| **FR-27** | **Remote volume management** The system shall allow an administrator to adjust presentation-client playback volume remotely, where supported by the operating system. **Verification**  Changing a room’s volume setting changes its test client’s playback volume. | **COULD** |
| **FR-28** | **Priority announcements** The system shall allow an administrator to issue a priority message that temporarily interrupts the scheduled presentation and then resumes normal playback. **Verification**  Issuing a priority message replaces the normal content temporarily; the normal rotation resumes afterward. | **COULD** |
| **FR-29** | **Multiple event profiles** The system shall allow administrators to keep separate event configurations, content collections, and schedules for multiple game jam events. **Verification**  Switching the active event changes the eligible content and schedule without overwriting another event’s configuration. | **COULD** |
| **FR-30** | **Discord API integration** The system shall allow administrators to push information to the presentation system.. |  |

# **3\. Recommended validation and test approach**

Before implementation, review the complete catalogue with an event organizer to confirm the priority of each function, the supported media formats, the presentation operating systems, and the expected interaction between the administrator and room clients. Convert verified requirements into test cases with documented preconditions and pass/fail results.

**Core workflow  —**  Register two rooms; attach clients; publish a text item, an image, and a video; confirm room-specific assignment and automatic updates.

**Remote operations  —**  Trigger a targeted audio alert; verify room status and the currently displayed item from a separate administrator device.

**Resilience  —**  Test idle/sleep prevention, temporary network loss, cached playback, reconnection, and stale-client detection.

**Real-event evaluation  —**  During an actual game jam, record functional test outcomes, unexpected failures, and feedback from administrators. Retest fixes after the event.

# **4\. Open decisions and boundaries**

**Media support  —**  Confirm required file formats, maximum file sizes, and whether audio accompanies videos or may play independently.

**Client environment  —**  Confirm operating system, browser/application choice, classroom privileges, and policies that may override sleep-prevention requests.

**Event operation  —**  Agree on what “online” means, acceptable synchronization delay, offline caching capacity, and alert handling during video playback.

**Jamvote.ee API  —**  Verify API documentation, access permissions, and available voting data before committing to FR-25 and FR-26.

**Related project websites:** gamejams.cs.ut.ee   \|   jamvote.ee
