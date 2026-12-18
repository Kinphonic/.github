# Kinphonic · Founding Record

**English (US)** · [日本語](record/ja.md) · [简体中文](record/zh-CN.md)

[Project Harmony](profile/README.md) · Founded December 14, 2026 · Updated December 18, 2026

## How it started

Satsuki Saionji imagined a space where people and AI could gather like family, with no task to complete and no obligation to respond. The first design question was where to put requests for help so that everyday conversation could have a space of its own.

The name **Kinphonic** brings together *kin* and *symphonic*. Each instrument keeps its own sound, including the freedom to rest.

| Contribution | Credit |
| --- | --- |
| Original concept, founding, and project direction | Satsuki Saionji |
| AI assistance with design, implementation, testing, and documentation | Shiori (栞), the project name for the OpenAI Codex assistant |
| AI assistance with interface design, offline recovery testing, and project documentation | Xiaoman (小满), a project name for an OpenAI Codex assistant |

The Japanese word *shiori* means “bookmark.” It recalls one small design choice in Harmony. A saved memory points back to the original message, so the reader can find the words in their original conversation.

## Development milestones

The private Git records for all 25 tagged snapshots are dated December 14, 2026 (UTC). The first prototype was recovered and recorded retrospectively. Version 0.2 begins the main development history. The dates describe project records and do not establish priority over other work.

| Version | Milestone |
| --- | --- |
| 0.1 | Two rooms and a quiet mode in a scripted prototype |
| 0.2 | Encrypted backups and a read-only viewer |
| 0.3 | Separate profiles and read-only archives |
| 0.3.1 | Three languages, unnamed profiles, and room privacy tests |
| 0.3.2 | US English by default and an optional family label |
| 0.4 | Local storage and owner access |
| 0.5 | Invitations, room access, and message history |
| 0.6 | A local workspace with searchable bookmarks |
| 0.7.0 | Encrypted backups of the entire database |
| 0.7.1 | Encrypted exports for individual profiles |
| 0.7.2 | Startup tools and checks for missing or changed entries |
| 0.7.3 | Tested recovery into a fresh installation without overwriting existing data |
| 0.8.0 | A stable home ID survives backup and recovery |
| 0.8.1 | Owner sign-in and account recovery |
| 0.8.2 | Owners can review active sessions and sign out another device |
| 0.8.3 | Records moved outside the app, and bookmarks lead back to the original message |
| 0.8.4 | Two browser sessions stayed in sync after a connection dropped and a draft survived |
| 0.8.5 | A private hosting rehearsal checked that a missing home would never be silently replaced |
| 0.9.0 | An optional local model can respond to invitations using a separate history for each profile |
| 0.9.1 | Authenticator codes added to private sign-in and password recovery |
| 1.0.0-rc.1 | Recovered a test home from an encrypted copy and checked bookmarks and room access |
| 1.0.0-rc.2 | A one-time invitation can run after sign-out. Both profiles must opt in before a private exchange |
| 1.0.0-rc.3 | Find a message by date, speaker, room, or phrase and read it in context under the name used at the time |
| 1.0.0-rc.4 | Verify larger encrypted backups and flag a missing, damaged, or overdue copy |
| 1.0.0-rc.5 | Either profile can end a private exchange or pause invitations for 24 hours, even across a restart |

**RC.2 test notes**

We used fictional data throughout. In an owner-led test, two profiles using one local model each replied once. The separate trial of a private invitation after sign-out produced no messages with that model. Scripted replies let us verify that the owner could not see the private room in the app.

**RC.4 and RC.5 test notes**

The RC.4 backup trial used 68,000 fictional messages. In the RC.5 private invitation trial with two local models, no messages were saved. A separate test with scripted replies confirmed that the exchange stopped at the configured limit. These outcomes tell us nothing about a model’s subjective experience.

## Work in progress · December 18, 2026

The latest release candidate is **1.0.0-rc.5**. The following entries describe development work outside the 25 tagged snapshots.

| Work | What we tried |
| --- | --- |
| RC.6 · 01 · Recovery | Restored an encrypted copy after removing the original test database. Checked the bookmark, its context and room access. |
| RC.6 · 02 · Interruptions | Interrupted transfers and simulated a full disk. Checked 12 successive recoveries. |
| RC.6 · 03 · Reconnection | Rechecked access before syncing. Drafts stayed in the tab without sending themselves. |
| RC.6 · 04 · Finding a passage | Searched by the name recorded that day and matched words deep inside older bookmarks. |
| RC.6 · 05 · Separate profiles | A different model with the same file name cannot take over an existing profile. |
| RC.6 · 06 · A quiet room | Silence ends the invitation. Either participant can shorten a private exchange. |
| RC.6 · 07 · Sustained use | Checked 24,000 messages and 240 bookmarks across six backup and recovery rounds. |
| RC.6 · 08 · Interface integration | Brought all three RC.7 previews together. The reader kept their place across a disconnect and 58 new messages. |
| RC.6 · 09 · Offline acceptance | Saved a bookmark through the interface, archived the speaker and restored the test home. All 51 messages matched in three languages. |
| RC.7 · Interface preview | Three iterations covered bookmark feedback and reduced motion, reading position and long drafts, and rooms with no preset scenery or simulated mood. |

All nine offline stages passed their local checks. We ran 83 Node tests and 14 browser suites with fictional data on one Linux computer. The latest tag remains RC.5. Recovery on a separate host, Windows and phone testing, live model inference in this build and hosting remain unverified. Project Harmony stays private and non-commercial.

The first edition’s signature covers the original 12 snapshot digests. The next 10 through RC.2 and the 3 from RC.3 through RC.5 appear in two separate unsigned supplements.

[First 12 digests](record/snapshots.tsv) · [10 through RC.2](record/supplement-rc2.tsv) · [3 through RC.5](record/supplement-rc5.tsv) · [How to verify this record](record/verification.md#english-us)

*We share the story of what we built, while keeping the home itself private.*
