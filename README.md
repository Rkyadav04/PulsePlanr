# PulsePlanr

**One workspace to organize the work that keeps an organization moving.**

PulsePlanr is an early-stage organization-management platform being built with the goal of giving teams, small businesses, nonprofits, community groups, and other organizations one place to coordinate their people and day-to-day work.

The long-term vision is to make practical organization software accessible: free to use, open source, self-hostable, and extensible by the people and communities that depend on it.

> **Project status:** Early development / pre-release. The organization and membership foundation exists today. Several larger product areas described below are planned and are not yet implemented. PulsePlanr is not production-ready yet.

---

## Why PulsePlanr?

Many organizations coordinate their work across disconnected spreadsheets, chat tools, calendars, task boards, and documents. That can make it difficult to understand who is responsible for what, keep information organized, and maintain a shared view of the organization.

PulsePlanr aims to bring the essential building blocks of organization management into one coherent workspace. It is being designed for organizations that want control over their workflows and data, including teams that prefer to host and operate their own software.

The project is intended to be useful across countries, industries, and organization sizes—not tied to one local market or a single type of business.

## Product principles

- **Accessible:** Build a genuinely useful community edition that organizations can use without a mandatory paid subscription.
- **Open and extensible:** Make the code understandable and adaptable so developers can add workflows and integrations.
- **Self-hostable:** Aim to let organizations run the platform on infrastructure they control.
- **Organization-first:** Keep people, membership, roles, and future work records scoped to the right organization.
- **Practical by default:** Prioritize dependable everyday workflows over features that look impressive but are difficult to maintain.
- **Privacy and security:** Treat organizational information, permissions, and account security as core product requirements.

## What works today

The current codebase contains an initial Django application with these implemented areas:

- User registration, login, logout, and profile pages.
- A custom user model with optional phone and avatar fields.
- Organization creation and organization dashboard pages.
- Organization membership with `admin`, `manager`, and `employee` roles.
- Email-based organization invitations with unique tokens and an expiry timestamp.
- Invitation acceptance and pending-invitation views.
- Organization settings, member role changes, member removal, and organization deletion views.

**Important:** This is an inventory of functionality present in the current source, not a guarantee that every workflow is fully tested or production-safe. These flows need automated tests and security review before a stable release.

## Product roadmap

The following areas describe the intended direction. They should be treated as planned work unless they are explicitly listed under **What works today**.

| Area | Intended capability | Status |
|---|---|---|
| Identity and profiles | Accounts, authentication, and user profiles | Initial implementation |
| Organizations and membership | Create organizations, invite people, manage membership and roles | Initial implementation; hardening needed |
| Projects and tasks | Projects, task ownership, priorities, due dates, and progress | Planned; app scaffold exists |
| Team communication | Organization-scoped conversations and updates | Planned; app scaffold exists |
| Calendar and scheduling | Shared schedules, meetings, and availability | Planned |
| Notifications | In-app and email notifications for important activity | Planned |
| API and integrations | Versioned APIs for web, mobile, and third-party integrations | Planned; app scaffold exists |
| Reporting | Useful views of organization activity and work progress | Planned |
| Administration and auditability | Fine-grained permissions, activity history, and organization controls | Planned / needs design |

The roadmap will evolve with feedback from organizations and contributors. Feature proposals and implementation progress should be tracked through GitHub Issues and Projects rather than treated as delivery commitments.

## Who is PulsePlanr for?

PulsePlanr is being designed for a broad range of groups that need to coordinate people and work, for example:

- Small businesses and growing teams.
- Nonprofits, clubs, and community organizations.
- Educational groups and project teams.
- Independent organizations that want a self-hosted alternative to fragmented tools.
- Developers who want to learn from, extend, or contribute to a Django-based organization-management application.

These are intended audiences. The project has not yet established adoption across these groups.

## Technology

The current repository is built around:

- **Backend:** Python and Django.
- **Web interface:** Django templates, HTML, and CSS.
- **API foundation:** Django REST Framework is included in the project configuration; a complete public API is not yet implemented.
- **Realtime foundation:** Django Channels is included in the configuration; realtime product workflows are not yet implemented.
- **Database configuration:** MySQL.
- **Supporting components:** django-cors-headers, django-filter, django-storages, Simple JWT, and a Redis channel layer are referenced by the current settings.

The dependency manifest and reproducible local setup are still being prepared. Installation instructions will be finalized after the dependency versions, environment configuration, and database setup have been verified.

## Repository layout

```text
PulsePlanr/
├── api/                 # API application scaffold
├── comms/               # Communication application scaffold
├── core/                # Accounts, organizations, memberships, invitations
├── projects/            # Project-management application scaffold
├── pulseplanr/          # Django project configuration and URL routing
├── templates/           # Shared and application templates
├── manage.py
└── README.md
```

## Development status and contribution

PulsePlanr is in an early development stage. The immediate engineering priorities are:

1. Correctness and security of organization ownership, invitations, membership changes, and role enforcement.
2. Automated tests for authentication, organization isolation, permissions, and invitation lifecycle.
3. Reproducible development setup, including a maintained dependency file and safe environment-variable defaults.
4. Continuous integration so changes are checked automatically.
5. Clear contribution, security-reporting, and community-guideline documents.
6. Incremental delivery of project/task workflows before expanding into additional modules.

Contributions, bug reports, and thoughtful feature proposals will be welcome once the contribution guidelines and project license are in place. Until then, please open an issue to discuss a substantial change before investing time in a pull request.

## Open-source licensing

**A license has not yet been selected or added to this repository.** The intention is to release PulsePlanr as free and open-source software, but that intention alone does not grant permission to use, modify, or redistribute the code. A recognized open-source license must be added before the project is represented as officially licensed open source or begins accepting code contributions under that license.

## Security

Do not use the current development version with real organizational or personal data. Security controls, permission boundaries, deployment configuration, and dependency management are still being reviewed.

Please do not publish passwords, API keys, database credentials, private user data, or production configuration in issues or pull requests. A dedicated `SECURITY.md` and private vulnerability-reporting process should be added before a public release.

## Maintainer

**Ravinder Kumar** — project creator and current lead developer.

- GitHub: [@Rkyadav04](https://github.com/Rkyadav04)
- Repository: [github.com/Rkyadav04/PulsePlanr](https://github.com/Rkyadav04/PulsePlanr)

## Current project goal

Build PulsePlanr into a dependable, accessible, and community-driven organization-management platform—one that helps organizations coordinate their people and work in one place while retaining control over their software and data.

If this direction resonates with you, follow the repository for development updates and share feedback through GitHub Issues.
