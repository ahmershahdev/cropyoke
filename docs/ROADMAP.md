# Cropyoke enterprise delivery roadmap

All ten milestones are planned and tracked. Incrementally implement, test and verify each workstream. Dates remain open until estimated. Each milestone has one tracking issue with two detailed workstreams and explicit acceptance checks.

## M1 - Product research, domain architecture and delivery foundation

- [ ] Define product scope, roles, journeys, original design and accessibility targets. Analyze at least three relevant design/product references and meaningful industry workflows. Document role/action matrix, logical ERD, architecture, domain invariants, security threats, data licensing and local sandbox boundaries. Roles: Farm owner, farm manager, field worker, agronomist reviewer, inventory operator, administrator.
- [ ] Establish repository conventions, pinned toolchains, modular architecture, API contracts, fixtures, Compose plan, CI and test strategy. Planned stack: Flutter/Dart, Riverpod or BLoC, Drift/SQLite, isolates, platform channels, Android/iOS, optional Flutter Web/shared console, TypeScript API, PostgreSQL, Redis and background jobs.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M2 - Secure platform, identity and test foundation

- [ ] Implement supported registration/invitation, verified normalized unique and non-disposable email policy, strong password authentication and MFA where accounts apply, scoped RBAC/tenancy, session/token lifecycle, admin bans/appeals and role/action tests.
- [ ] Implement typed validation, protected API, CSRF and nonce CSP for browser surfaces, rate limits, authorization and safe projections, audit, quarantine scanning, signature/replay defense, secure local configuration, CI gates and baseline integration/smoke tests. Add mobile secure storage, native permissions, device/session lifecycle and offline safety.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M3 - Farm, fields and crop lifecycle

- [ ] Multi-farm and plot GIS, field boundaries, crop seasons, planting records, field assignments and activity logs.
- [ ] Crop calendars, work orders, recurring tasks, field worker assignment, resource and harvest planning.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M4 - Field scouting and sensor ingestion

- [ ] Offline GPS-tagged observations, photos, issue/severity reports, weather and sensor fixtures, field maps with local cache.
- [ ] BLE/device adapter with simulated sensors, telemetry validation, threshold alerts and data history; human review of observations.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M5 - Resources and inventory

- [ ] Irrigation schedule and water-use records, equipment maintenance, input inventory, stock movements and usage approvals.
- [ ] Harvest collection, batch traceability, labor and cost records, sales records and configurable reports.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M6 - Analytics and collaboration

- [ ] Season comparison, field health trends from recorded observations, yield and cost analytics, exports and farm dashboards.
- [ ] Team collaboration, tasks, notes and push alerts, access-sharing by farm/plot, audit history and optional weather adapter.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M7 - Offline maps, mobile sync and data quality

- [ ] Dart isolates for image/geo processing, conflict resolution, background queues, stale sensor and location feedback.
- [ ] Evaluate basic forecast/sensor summaries using local fixtures, avoid prescriptive chemical or safety guidance, validate high-volume telemetry and offline reconnection.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M8 - Design excellence, security and operational resilience

- [ ] Complete purposeful mobile/web interfaces and all loading, empty, errors, offline/reconnect, accessibility, dark/light/system themes and responsive workflows. Add public-page SEO, structured data, breadcrumbs, clean URLs, gzip/Brotli, safe caching/invalidation, 404, public-only llms.txt and performance/visual reviews where relevant.
- [ ] Verify threat model, injection, access/tenant checks, signatures and audit, replay/races, abuse controls, resource/PDoS, malicious/corrupt file quarantine and scanner failure, secret/dependency/container scans, data retention, backup/restore, observability and safe recovery. Sensitive farm coordinates, device spoofing, unauthorized access across farms, corrupt image/sensor uploads, incorrect readings; user-confirmed decisions and neutral observations.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M9 - Full branch coverage, E2E, concurrent users and stress repair

- [ ] Require 100% scoped first-party project-wide branch coverage with module gates and documented generated/vendor exclusions only. Build role/action-to-test matrix. Exercise every supported task, failure, retry and denied action with unit, integration, contract, E2E and specific regression tests. Native unit/widget/integration tests and real/emulated Android device flow tests. Add iOS simulator/build verification when a compatible macOS runner is available. Test lifecycle, deep links, permission denial/revocation, background jobs, notifications, secure storage, offline queue, reconnect, orientation, low bandwidth, accessibility and battery/resource limits.
- [ ] Run local Docker-backed smoke and complete workflows with 5 then 10 independent concurrent users or clients across roles, including race barriers. Use native E2E for mobile and Playwright for browser surfaces; run k6 load/stress/spike/soak on local environment, container restarts, faults, backup/restore, security and usability. Record failures, repair bugs, add regressions and rerun.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.

## M10 - Release validation, portfolio documentation and wiki

- [ ] Reproduce clean clone build and seed, run full CI/coverage, E2E and 5/10-user scenarios, load/stress, security, data integrity and stack-specific evaluation. Fix release blockers and retest. Publish measured reports, reproducible commands, limitations, SBOM, local Docker demo and release tag. Hosted deployment optional.
- [ ] Create original logo, actual architecture/ERD and stack diagrams (Mermaid), accurate setup, demo, API/user guides, model cards where appropriate, real screenshot grid (2x2 or 3x3) with alt text and aligned formatting. Update accurate public llms.txt/llms-full.txt and GitHub wiki/sidebar. Verify links and real evidence.

**Exit criteria:** Both workstreams meet acceptance, required checks pass, risks and actual verification are documented. Update tests and final evidence before closing the milestone.
