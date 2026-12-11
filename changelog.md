## 8.6.1 - 2026-12-11
* chore: reorder require statements in VitableConnect.rb
* Reorganize the order of `require_relative` directives in the main
* library entry point. The `employer_id` type is moved from before
* `limit`/`page`/`search` to after `include_cancelled`, aligning it
* with the logical grouping of query-parameter types.
* Key changes:
* Moved `require_relative "VitableConnect/types/employer_id"` to after `include_cancelled` and before `benefit_plan_year_id`
* No public API surface, behavior, or type definitions were altered
* 🌿 Generated with Fern

## 8.6.0 - 2026-11-25
### Added
* **`MemberEnrollment#requires_qle_for_termination`** — new required boolean field indicating whether a qualifying life event is needed to terminate the enrollment.
* **`MemberEnrollment#plan_selection_required`** — new required boolean field indicating whether plan selection is required for the enrollment.
### Changed
* **`EnrollmentsClient#terminate`** — inline documentation updated to reflect that the QLE exemption applies to all allowance-based plans (ICHRA, QSEHRA, and GCHRA), not only ICHRA; also clarifies that the past-dated carrier policy end date applies when the benefit requires an external plan.

## 8.5.1 - 2026-11-20
* chore: update inline documentation for contribution strategy types
* Refresh the YARD/comment descriptions on `ContributionStrategy` and
* `IchraContributionClass` to reflect updated terminology. The
* `ContributionStrategy` doc now describes the selection logic in terms of
* allowance-based products (allowance classes vs tier-priced) rather than
* the plan year's `family` field (ICHRA vs tier-priced). The
* `IchraContributionClass` doc now refers to the class as an "allowance
* contribution class" rather than an "ICHRA contribution class".
* Key changes:
* Updated `ContributionStrategy` comment to reference allowance-based product logic instead of ICHRA/family-based logic
* Updated `IchraContributionClass` comment to use "allowance contribution class" terminology
* 🌿 Generated with Fern

## 8.5.0 - 2026-11-18
### Added
* **`BenefitFamily::HRA`** and **`BenefitFamilyParamItem::HRA`** — new `"hra"` enum value added to both benefit family types.
* **`ProductCode::QSEHRA_REIMBURSEMENT_ONLY`** and **`ProductCode::GCHRA_REIMBURSEMENT_ONLY`** — two new product code constants for QSEHRA and GCHRA reimbursement-only plans.
* **`MemberLegalDependent#legal_dependent_id`** — new required (non-nullable) string field added to the `MemberLegalDependent` response type.

## 8.4.0 - 2026-11-10
### Added
* **`vitable_organization`** optional parameter on `EmployeesClient#get` and `EmployeesClient#update` — when supplied, the value is sent as the `X-Vitable-Organization` HTTP header to scope the request to a specific organization.
* **`GetEmployeesRequest#vitable_organization`** and **`PatchedUpdateEmployeeRequest#vitable_organization`** — new optional fields (mapped to the `X-Vitable-Organization` header) on the corresponding request types.
### Changed
* **`EmployeesClient#update`** inline documentation expanded to describe 404, 403 (`organization_access_denied`), 422 (`email_taken`, `invalid_account_update`), and 400 (`invalid_employee_update`, `employee_already_terminated`) error responses.

## 8.3.1 - 2026-11-06
* chore: document 409 conflict behavior for employee update endpoint
* Expand the inline documentation for the `update` method on the
* employees client to describe the 409 `employer_has_hris_connection`
* error response. The new doc text clarifies exactly when the conflict
* is raised (changes to `employee_class`, `compensation_type`, or
* `start_date` for employers with active, pending, or inactive HRIS
* connections) and notes that paused connections do not block, and that
* re-sending current values with a new `effective_date` is permitted.
* Key changes:
* Extended the YARD comment on `EmployeesClient#update` to document the 409 conflict response and its conditions
* Clarified that paused HRIS connections do not trigger the conflict
* Noted the allowed workaround of re-sending current values with a new effective_date
* 🌿 Generated with Fern

## 8.3.0 - 2026-11-05
### Added
* **`VitableConnect::Types::MemberEnrollment#requires_external_plan`** — new non-nullable boolean field indicating whether the enrollment requires an external plan.

## 8.2.0 - 2026-11-03
### Added
* **`VitableConnect::Types::ElectionStatusItem::UPCOMING`** and **`VitableConnect::Types::PlanYearEnrollmentElectionStatus::UPCOMING`** — new `"Upcoming"` enum value added to both election status types, allowing callers to represent enrollments that are scheduled but not yet active.

## 8.1.0 - 2026-10-26
### Added
* **`VitableConnect::Enrollments::Types::TerminateEnrollmentRequest#carrier_coverage_end_date`** — new optional field allowing ICHRA callers to specify the date the carrier policy actually ended, which may be in the past.
* **`VitableConnect::Types::MemberEnrollment#answered_at`** — new nullable field exposing the timestamp at which the enrollment was answered.

## 8.0.0 - 2026-10-16
### Breaking Changes
* **`VitableConnect::Client#initialize`** — the `vitable_organization:` keyword argument has been removed; callers passing it at construction time will receive an `ArgumentError`. Migrate by passing `vitable_organization:` directly to each individual API method call instead.
### Added
* **`vitable_organization:` per-request parameter** — every method on `VitableConnect::Employers::Client`, `VitableConnect::Enrollments::Client`, and `VitableConnect::Members::Client` now accepts an optional `vitable_organization:` keyword argument that injects the `X-Vitable-Organization` header for that single request.
* **`VitableConnect::Types::XVitableOrganization`** — module re-introduced providing `load` and `dump` helpers for the organization header value.
* **`VitableConnect::Employers::Types::ListHrisProvidersEmployersRequest`** — new request model for the list HRIS providers endpoint, supporting the optional `vitable_organization` field.

## 7.0.0 - 2026-10-16
### Breaking Changes
* **`vitable_organization` field** — removed from all employer, enrollment, and member request models; migrate by passing `vitable_organization:` once to `VitableConnect::Client.new` instead of setting it per-request.
* **`VitableConnect::Types::XVitableOrganization`** — module deleted; remove any direct references to this type.
* **`VitableConnect::Employers::Types::ListHrisProvidersEmployersRequest`** — class deleted; remove any usage.
### Added
* **`VitableConnect::Client#initialize`** — now accepts an optional `vitable_organization:` keyword argument that automatically injects the `X-Vitable-Organization` header into every request.
* **`VitableConnect::Types::Member#individual_income_in_cents`** and **`#household_income_in_cents`** — new optional fields exposing individual and household income in cents on the member type.
* **`VitableConnect::Types::MemberAddress#county_name`** — new optional field exposing the county name associated with a member's address.

## 6.0.0 - 2026-10-15
### Breaking Changes
* **`VitableConnect::Types::MemberEnrollment#in_last_month_of_coverage`** has been renamed to **`plan_year_ends_this_month`**. Update any code reading this field to use the new name; the field type and nullability are unchanged.

## 5.2.0 - 2026-10-02
### Added
* **`VitableConnect::Members::Client#create_dependent`** — new method that saves a spouse or child dependent for a member, posting to `v1/members/:member_id/dependents`; returns a `SavedMemberDependentResponse` with `created: true` for new dependents or `created: false` when an existing active match is reused.
* **`VitableConnect::Members::Types::CreateMemberDependentRequest`** — request model for the new endpoint, with required fields `member_id`, `first_name`, `last_name`, `date_of_birth`, `relationship`, and `address`, plus optional fields `suffix`, `sex_at_birth`, `gender`, `email`, `phone`, and `vitable_organization`.
* **`VitableConnect::Types::CreateMemberDependentAddressRequest`** — address model used within the create-dependent request, accepting `address_line1`, `city`, `state`, and `zipcode` (required) plus optional `address_line2`.
* **`VitableConnect::Types::SavedMemberDependent`** — response model representing a saved dependent row, including `member_id`, `primary_member_id`, `first_name`, `last_name`, `relationship`, `date_of_birth`, `age`, `sex_at_birth`, `legal_dependent_id`, and `created`.
* **`VitableConnect::Types::SavedMemberDependentResponse`** — wrapper response type containing a single `SavedMemberDependent` in its `data` field.

## 5.1.0 - 2026-09-28
### Added
* **`VitableConnect::Types::PlanYearIchraAffordability`** — new enum with `AFFORDABLE` and `NOT_AFFORDABLE` values indicating whether an ICHRA plan year meets affordability requirements.
* **`VitableConnect::Types::MemberEnrollment#plan_year_ichra_affordability`** — new nullable field exposing the ICHRA affordability status for a member's enrollment.
* **`VitableConnect::Types::PlanYearEnrollment#plan_year_ichra_affordability`** — new nullable field exposing the ICHRA affordability status on a plan year enrollment.

## 5.0.0 - 2026-09-24
### Breaking Changes
* **`VitableConnect::Types::AccessMethod`** has been removed. Replace any references with `VitableConnect::Types::PayrollAccessMethod`, which carries the same `SELF_SETUP` and `NEEDS_HELP` values.
* **`VitableConnect::Types::AdditionalAccessMethod`** has been removed. The `additional_access_method` field on `SubmitPayrollAccessSetupRequest` now uses `VitableConnect::Types::PayrollAccessMethod`; update any constant references accordingly.
* **`VitableConnect::Types::BenefitPlanNetwork#address`** now returns a `DetailedAddress` instead of an `Address`. Update any code that reads fields from this object to use the new `DetailedAddress` shape.
### Added
* **`VitableConnect::Types::PayrollAccessMethod`** — unified enum replacing the former `AccessMethod` and `AdditionalAccessMethod` enums, used for both primary and additional payroll access method fields.
* **`VitableConnect::Types::DetailedAddress`** — new structured address model with `address_line_1`, `address_line_2`, `city`, `zipcode`, `state`, `latitude`, `longitude`, `county_fips_code`, and `county_name` fields.

## 4.1.0 - 2026-09-22
### Added
* **`VitableConnect::Types::MemberEnrollment#enrolled_date`** — new nullable `String` field exposing the date a member was enrolled, available alongside the existing `issued_date` and `enrollment_window_start` fields.

## 4.0.0 - 2026-09-16
### Breaking Changes
* **`VitableConnect::Organizations::Client#create`** has been removed. Any calls to `client.organizations.create(...)` will raise `NoMethodError`; remove or replace these call sites.
* **`VitableConnect::Organizations::Types::CreateOrganizationRequest`** has been removed. Replace any direct references to this class with your own request construction or remove them entirely.
* **`VitableConnect::Types::Organization`** has been removed. Any code that references this class (e.g. `is_a?` checks, constant lookups, or return-value handling) must be updated; use `VitableConnect::Types::OrganizationMembership` for organization data returned by the list endpoint.

## 3.0.0 - 2026-09-11
### Breaking Changes
* **`VitableConnect::Types::CreateOrganizationRequestType`** has been removed. Replace any references with `VitableConnect::Types::OrganizationType`, which carries the same enum values.
* **`VitableConnect::Types::OrganizationsListResponse#organizations`** now returns an array of `OrganizationMembership` instead of `Organization`. Update any code that accesses fields on these objects to use the new `OrganizationMembership` shape.
### Added
* **`VitableConnect::Types::OrganizationMembership`** — new model returned in the organizations list, containing `id`, `name`, `type`, `idp_org_id`, `idp_provider`, `super_in`, and `role` fields so callers can see the authenticated user's role within each organization.
* **`VitableConnect::Types::OrganizationUserRole`** — new enum with values `ADMIN`, `OPERATIONS`, `SALES`, and `ENROLLMENT_AGENT`, used by `OrganizationMembership#role`.

## 2.1.0 - 2026-09-08
### Added
* **`vitable_organization`** — optional parameter added to all employer, enrollment, and members client methods, sending the `X-Vitable-Organization` HTTP header to scope requests to a specific organization.
* **`VitableConnect::Types::XVitableOrganization`** — new type for serializing and deserializing the `X-Vitable-Organization` header value.
* **`VitableConnect::Employers::Types::ListHrisProvidersEmployersRequest`** — new request type for the `list_hris_providers` endpoint, supporting the `vitable_organization` header field.
* **`vitable_organization`** field added to enrollment request types `GetEnrollmentsRequest`, `ReissueEnrollmentRequest`, and `TerminateEnrollmentRequest`, mapping to the `X-Vitable-Organization` header.

## 2.0.0 - 2026-09-08
### Breaking Changes
* **`VitableConnect::Types::Operation`** has been renamed to **`VitableConnect::Types::GroupMemberSyncFailureOperation`**. Update any references to `Operation` (e.g. constant lookups or `is_a?` checks) to use `GroupMemberSyncFailureOperation` instead.

