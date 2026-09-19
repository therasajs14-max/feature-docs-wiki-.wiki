The Library lets Candidates access learning materials across different events. A library resource can be created once and placed on multiple events, while Candidates can open materials, bookmark them, and track their progress.

## The Library

A **Library Resource** is created once and can be attached to multiple events through an `EventResource`. This allows the same material to be reused across events without creating duplicate resources.

Library resources can be in the following states:

- **Draft** — Resource is being prepared.
- **Active** — Resource is available for use.
- **Archived** — Resource is no longer actively maintained.

Library-backed resources remain editable from the original Library resource. When a resource is placed on an event, the placement is treated as an `EventResource`.

> **Important:** There is no separate Library join table. Library resources are connected to events through normal `EventResource` rows using `libraryResourceId`.

This keeps library-backed materials  compatible with existing  event resources. Candidate-facing  features  such as  progress,bookmarks, and  event materials continue to  work without needing a separate Library-specific structure.

## Event Resources

`EventResource` represents the materials available for a particular event.

| **Resource Type** | **Purpose** |
|---|---|
| `Pdf` | PDF-based material |
| `Document` | Document-based material |
| `Slides` | Presentation or slide material |
| `StudyMaterial` | Learning or study content |
| `Video` | Video content |
| `ExternalLink` | Link to an external resource |
| `PaymentLink` | Payment-related link |

Resources can have one of two visibility settings:

| **Visibility** | **Who Can Access** |
|---|---|
| `RegisteredOnly` | Candidates who meet the event registration requirement |
| `Public` | Candidates who are allowed to access the public resource |

Visibility is resolved **on the server**. The Candidate interface does not receive the complete resource list and then decide which resources to hide.

## What a Candidate Can Do

Candidates can access materials from their Library or directly from an event page.

They can:

- Open available materials.
- Bookmark resources for later access.
- View which materials they have already opened.
- Track their material progress across events.

When a Candidate opens a material, the platform records the activity through `MaterialView`.

## Progress Tracking

Material progress is based on the learning materials that a Candidate can actually open.

The following resource types count toward progress:

```text
Pdf
Document
Video
Slides
StudyMaterial