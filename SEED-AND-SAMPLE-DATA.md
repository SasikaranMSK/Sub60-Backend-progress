# Seed & Sample Data Inventory (`sub60_dev`)

This guide documents all reference seed data and sample operational data currently available in the `sub60_dev` PostgreSQL database (verified via `tools/Sub60.SqlDumpImporter --inspect-db`).

## Data Sources

1. **Startup Reference Seeders (`IDataSeeder`)** — run automatically when `Database:MigrateOnStartup=true`:
   - `Auth`: `RolePermissionsSeeder` (8 system roles + permission claims), `EmailProviderSeeder`, `SuperAdminSeeder`.
   - `Customers`: [`CatalogReferenceSeeder.cs`](../../Modules/Customers/Catalog/Infrastructure/CatalogReferenceSeeder.cs) (service types, pallet types, equipment, DG classes, failure reasons, notification events/templates, recipient change rules, default service policy & pricing draft).
   - `Fleet`: [`FleetReferenceSeeder.cs`](../../Modules/Fleet/Shared/Infrastructure/FleetReferenceSeeder.cs) & [`CarrierPartnerSeeder.cs`](../../Modules/Fleet/Carriers/Infrastructure/CarrierPartnerSeeder.cs) (vehicle types, driver groups, partner carriers & service areas).
   - `Policies`: [`PoliciesReferenceSeeder.cs`](../../Modules/Policies/Shared/Infrastructure/PoliciesReferenceSeeder.cs) (allocation policy & version).
   - `Finance`: [`FinanceReferenceSeeder.cs`](../../Modules/Finance/Shared/Infrastructure/FinanceReferenceSeeder.cs) (pay item types).
   - `Depot`: [`DepotReferenceSeeder.cs`](../../Modules/Depot/Shared/Infrastructure/DepotReferenceSeeder.cs) (default `BNE` depot & bays if empty).
   - `Reporting`: [`ReportingReferenceSeeder.cs`](../../Modules/Reporting/Shared/Infrastructure/ReportingReferenceSeeder.cs) (fuel/grid CO2 emission factors).
   - `Governance`: [`GovernanceReferenceSeeder.cs`](../../Modules/Governance/Shared/Infrastructure/Data/GovernanceReferenceSeeder.cs) (branding, locales, sequences, lookup lists, data classifications, field policies).
2. **Legacy & Sample Dump Importer** — [`tools/Sub60.SqlDumpImporter`](../../tools/Sub60.SqlDumpImporter/Program.cs) importing `project files/Sub60Couriers_Complete_WithData.sql` (30,935 source rows) + fallback sample child rows (`driver_bank_accounts`, `vehicle_devices`, `account_billing_profiles`).
3. **Booking → Job Sample Scenarios (`SMP-BKG-01` .. `SMP-BKG-06`)** — targeted SQL sample set across 5 real business accounts.

---

## Live Non-Empty Tables by Schema

### `auth` (Identity, Roles & Sessions)
| Table | Rows | Notes |
|---|---|---|
| `auth.users` | 7 | Seeded `SuperUser`, test/admin accounts |
| `auth.roles` | 8 | `SuperAdmin`, `Admin`, `Supervisor`, `PricingManager`, `Dispatcher`, `Auditor`, `Customer`, `Driver` |
| `auth.role_claims` | 427 | Permission claims with `Own` / `All` scopes |
| `auth.user_roles` | 6 | Role memberships |
| `auth.email_providers` | 29 | Email domain metadata |
| `auth.refresh_tokens` / `user_tokens` | 251 / 2 | Active/historical session tokens |

### `customers` (Accounts, Catalog, Pricing, Bookings & Support)
| Table | Rows | Notes |
|---|---|---|
| `customers.business_accounts` | 3,788 | Approved & legacy business accounts (`1030COUR`, `10 ANTS`, `121GROUP`, `179`, `7CHEFS`, etc.) |
| `customers.account_contacts` | 5,261 | Account contacts |
| `customers.account_saved_addresses` | 19,174 | Saved customer addresses |
| `customers.account_billing_profiles` | 10 | Seeded billing profiles (`STANDARD`, `WEEKLY`, `EMAIL`, `14D`) |
| `customers.customer_profiles` | 16 | Customer profiles linked to accounts |
| `customers.customer_registrations` | 10 | Sample registration applications |
| `customers.service_types` | 16 | Courier service types |
| `customers.pallet_types` | 11 | Standard pallet definitions |
| `customers.equipment_types` | 14 | Vehicle/site equipment codes |
| `customers.dg_classes` | 15 | Dangerous goods classes |
| `customers.failure_reasons` | 10 | Delivery/pickup failure reason codes |
| `customers.recipient_change_rules` | 5 | Delivery change request rules |
| `customers.service_policy_versions` | 1 | Active service policy version |
| `customers.pricing_versions` | 2 | Pricing / rate card versions |
| `customers.promo_codes` | 10 | Sample promo codes |
| `customers.pricing_surge_rules` | 10 | Dynamic surge rules |
| `customers.places` / `place_hours` / `place_hours_exceptions` | 10 / 10 / 10 | Facility locations & operating hours |
| `customers.pickup_points` | 10 | Lockers / agency pickup points |
| `customers.delivery_slot_patterns` / `delivery_slots` | 10 / 10 | Delivery slot windows |
| `customers.quick_quotes` | 10 | Sample quick quotes |
| `customers.bookings` | 17 | 10 imported + `SMP-BKG-01`..`06` + test booking |
| `customers.booking_locations` | 35 | Pickup & delivery stops |
| `customers.booking_freight_items` | 18 | Freight lines |
| `customers.booking_consignments` / `booking_pieces` | 13 / 15 | Consignments & barcoded pieces |
| `customers.quotes` / `quote_lines` | 15 / 15 | Calculated quotes & line items |
| `customers.booking_schedules` | 10 | Recurring booking schedules |
| `customers.claims` | 10 | Sample freight claims |
| `customers.charge_adjustments` | 10 | Waiting-time / post-service adjustments |
| `customers.booking_feedbacks` | 10 | Customer ratings & comments |
| `customers.communications` | 10 | Outbound email/SMS logs |
| `customers.notification_events` / `notification_templates` | 18 / 22 | Notification event & template catalog |

### `booking`, `dispatch`, `routing` & `policies` (Jobs & Dispatch)
| Table | Rows | Notes |
|---|---|---|
| `booking.service_levels` | 16 | Job SLA service levels |
| `booking.jobs` | 14 | 10 imported + 4 jobs from `SMP-BKG-03`..`06` |
| `booking.sites` / `booking.job_stops` | 29 / 29 | PostGIS sites & ordered job stops |
| `booking.job_items` | 4 | Job freight items (`SMP-BKG-03`..`06`) |
| `dispatch.job_assignments` | 7 | Active driver/vehicle assignments |
| `dispatch.problem_rules` / `dispatch_problems` / `dispatch_fixes` | 1 / 16 / 27 | Operational problem scan rules & samples |
| `dispatch.planning_runs` / `geofence_events` / `road_closures` | 10 / 10 / 10 | Planning runs, geofence logs & closures |
| `routing.routes` / `routing.route_versions` | 10 / 10 | Driver routes & published versions |
| `policies.allocation_policies` / `allocation_policy_versions` | 1 / 1 | Active dispatch allocation policy |

### `fleet` (Drivers, Vehicles, Providers & Carriers)
| Table | Rows | Notes |
|---|---|---|
| `fleet.drivers` | 19 | Active drivers (linked to `home_depot_site_id`) |
| `fleet.driver_groups` | 11 | Driver groups |
| `fleet.driver_credentials` | 16 | Licences & compliance credentials |
| `fleet.driver_pay_profiles` | 18 | Driver pay profiles |
| `fleet.driver_bank_accounts` | 5 | Seeded masked bank/TFN sample profiles |
| `fleet.driver_shifts` / `shift_breaks` / `driver_unavailability_periods` | 1,359 / 10 / 9 | Calendar shifts, breaks & leave/blackouts |
| `fleet.driver_current_positions` | 10 | Driver GPS positions |
| `fleet.vehicles` | 17 | Active vehicles (linked to `home_depot_id`) |
| `fleet.vehicle_types` / `vehicle_models` | 13 / 15 | Vehicle types & cargo geometry models |
| `fleet.vehicle_devices` | 5 | Seeded MDT/telematics devices |
| `fleet.driver_vehicle_assignments` | 17 | Driver-to-vehicle defaults |
| `fleet.providers` | 10 | Subcontractor fleet providers |
| `fleet.carriers` / `carrier_service_areas` | 18 / 40 | Partner carriers & postcode coverage |

### `depot`, `finance`, `integrations`, `reporting`, `governance`, `media`
| Schema | Table | Rows | Notes |
|---|---|---|---|
| `depot` | `depots` / `depot_locations` | 10 / 1 | Depots (`BNE`, etc.) & bay locations |
| `depot` | `containers` / `manifests` / `depot_transfers` / `depot_inventory` / `depot_alerts` | 10 each | Depot custody, containers, manifests, line-haul & alerts |
| `depot` | `container_movements` / `manifest_items` / `transfer_containers` / `transfer_legs` | 10 each | Container movements, manifest items & line-haul legs |
| `finance` | `contractor_profiles` / `contractor_invoices` / `contractor_supers` | 17 / 10 / 10 | Contractor ABN/GST, RCTIs & super |
| `finance` | `invoices` / `invoice_lines` / `invoice_runs` / `credit_notes` / `account_statements` | 10 each | Invoices, batch runs, credit notes & statements |
| `finance` | `payments` / `credit_exceptions` / `expenses` / `accounting_sync_logs` / `tpar_lodgements` | 10 / 10 / 10 / 10 / 1 | Payments, credit exceptions, expenses & TPAR |
| `finance` | `driver_earnings` / `driver_pay_items` / `driver_payments` / `driver_payment_adjustments` | 10 / 31 / 10 / 10 | Driver pay items, earnings & settlement batches |
| `finance` | `job_costs` / `size_adjustments` / `pay_item_types` / `provider_invoices` / `cash_reconciliations` | 10 each | Costing, size adjustments, provider invoices & COD recon |
| `integrations` | `api_clients` / `carrier_quotes` / `carrier_bookings` / `carrier_tracking_events` | 10 each | External API clients, carrier quotes & tracking |
| `integrations` | `external_integrations` / `flight_statuses` / `import_batches` / `import_rows` / `import_errors` | 4 / 10 / 10 / 10 / 10 | Provider configs, flights & CSV import batches |
| `integrations` | `intake_parses` / `webhook_subscriptions` / `webhook_deliveries` | 10 each | AI intake parses & webhook subscriptions/deliveries |
| `reporting` | `emission_factors` / `job_emissions` | 5 / 10 | Verified fuel factors & CO2 snapshots |
| `governance` | `lookup_lists` / `company_branding` / `locales` / `sequences` / `field_policies` / `data_classification` / `policy_documents` | 21 / 1 / 2 / 13 / 3 / 5 / 10 | Lookup registry, platform defaults, sequences & policy docs |
| `governance` | `backup_runs` / `dr_tests` / `encryption_keys` / `key_rotation_jobs` / `privacy_incidents` / `role_data_scopes` / `sso_providers` | 10 / 10 / 10 / 10 / 10 / 12 / 10 | Privacy, DR, encryption keys, scopes & SSO providers |
| `media` | `files` | 10 | Sample media file records |
| `platform` | `mutation_receipts` | 9 | Idempotency audit receipts |

---

## Key Booking → Job Sample Scenarios (`SMP-BKG-01` .. `SMP-BKG-06`)

| Reference | Account Code | Booking Status | Quote (`AUD`) | Job Status | Stops | Pieces |
|---|---|---|---|---|---|---|
| `SMP-BKG-01` | `1030COUR` | `Draft` (`0`) | — | — | 2 | — |
| `SMP-BKG-02` | `10 ANTS` | `Quoted` (`1`) | `$203.50` | — | 2 | — |
| `SMP-BKG-03` | `121GROUP` | `Confirmed` (`3`) | `$264.00` | `Unallocated` (`2`) | 2 | `S60-SMP-BKG-03-P1` |
| `SMP-BKG-04` | `179` | `Assigned` (`5`) | `$341.00` | `Assigned` (`5`) | 2 | `S60-SMP-BKG-04-P1` |
| `SMP-BKG-05` | `7CHEFS` | `InProgress` (`6`) | `$462.00` | `InTransit` (`8`) | 3 (multi-stop) | `S60-SMP-BKG-05-P1`, `P2` |
| `SMP-BKG-06` | `1030COUR` | `Completed` (`7`) | `$214.50` | `Completed` (`10`) | 2 | `S60-SMP-BKG-06-P1` |

---

## Tables Intentionally Empty Until Runtime Workflows Run

The remaining tables start at `0` rows and are populated during live API/UI flows (or because their dump sample rows had no matching parent IDs):
- **Driver mobile & custody runtime**: `customers.booking_piece_scans`, `pickup_condition_attestations`, `recipient_identity_checks`, `recipient_otp_challenges`, `cash_on_delivery_orders`, `locker_reservations`, `nfc_tags`, `dispatch.driver_sync_events`, `driver_sync_conflicts`, `offline_grants`, `offline_packs`, `sync_batches`.
- **Runtime-only sessions**: `finance.payment_sessions`, `integrations.intake_inbox_items`, `voice_sessions`, `reporting.daily_driver_stats`, `daily_ops_stats`, `governance.sensitive_access_log`, `policy_acceptances`, `user_preferences`.
