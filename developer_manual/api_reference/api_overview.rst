.. _api_overview:

============
API Overview
============

The Nextcloud platform exposes several APIs, each targeting a distinct
development context — in-process server extensions, external HTTP
consumers, file operations, custom endpoints, and front-end integration.
The sections below describe each surface and the contracts it provides.

**OCP (PHP Public API)** is the internal PHP interface layer. If your
code runs inside the Nextcloud server process (traditional PHP apps),
this is how you interact with Nextcloud — looking up users, reading
files, sending notifications, registering settings. The ``OCP``
namespace is the stable contract that Nextcloud maintains across versions.

**OCS (REST API)** is the HTTP API for external consumers. Clients,
mobile apps, scripts, automation tools, and third-party services use
OCS to interact with Nextcloud over the network. It covers shares,
user management, status, AI task processing, translations, and more.
Responses follow a standardized XML/JSON format.

**WebDAV** is the file operations protocol. Every Nextcloud sync client
uses WebDAV under the hood. It handles uploading, downloading, listing,
searching, trashing, versioning, and commenting on files via HTTP verbs
like PROPFIND, MKCOL, MOVE, and REPORT.

**REST API Development** covers how to create your own HTTP endpoints
in your Nextcloud app, so external services can talk to your app. This
includes controller setup, CORS configuration, and guidance on choosing
between REST and OCS patterns.

**JavaScript APIs** are browser-side npm packages (``@nextcloud/axios``,
``@nextcloud/event-bus``, ``@nextcloud/router``, etc.) that your app's
front-end uses to interact with the Nextcloud web UI.

**External API** documents the legacy approach to creating OCS endpoints
and is preserved here for reference.
