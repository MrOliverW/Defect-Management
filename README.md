# Learning Practice: Defect Management

## Topics

- Defect identification
- Defect reports
- Severity and priority
- Defect status
- Defect tracking
- Root cause and process improvement

## Learning Objectives

- Identify when an actual result differs from an expected result.
- Distinguish between a product defect, test issue, and requested change.
- Write a clear and reproducible defect report.
- Assign an appropriate severity, priority, and status.
- Track a defect through retesting and closure.
- Identify possible causes and process improvements.

## The Product

The North Vacation Booking application allows users to create and view reservations.

The requirements state:

- A reservation may include 1–12 guests.
- A reservation may last 1–31 nights.
- Check-in must occur before checkout.
- All requested nights must be available.
- A valid reservation includes a one-time $50 cleaning fee.
- Invalid information must produce an error.

During testing, several unexpected results were observed that do not aline with the requirments!!!!. You will investigate and document them using the defect management process.

## Step 1: Classify the Findings

Find the defects in the application that do not match with the above requirments.
For each finding, decide whether it is most likely:

- A product defect
- A problem with the test
- A requested change
- Something that requires more investigation

Explain your decision.

<details>
<summary>Classification table</summary>

Finding | Classification | Explanation |
| :--- | :--- | :--- |
| **1. Single "Date" field instead of Check-in and Check-out** | Product Defect | Violates explicit requirements: *"A reservation may last 1–31 nights"* and *"Check-in must occur before checkout."* Without two date fields, duration and date order cannot be validated. |
| **2. Guest count allows >12 guests (e.g., 1,000 guests)** | Product Defect | Directly violates the requirement: *"A reservation may include 1–12 guests"* and *"Invalid information must produce an error."* |
| **3. Bookings can be created without selecting a rental property** | Product Defect | Violates *"All requested nights must be available"* and *"Invalid information must produce an error,"* as availability cannot be verified without a selected property. |
| **4. No $50 cleaning fee applied or displayed on bookings** | Product Defect | Directly violates the requirement: *"A valid reservation includes a one-time $50 cleaning fee."* Neither the Add Booking form nor the Bookings list calculates or displays this fee. |
| **5. Users can book dates in the past (e.g., 2025-04-17)** | Product Defect | Violates *"All requested nights must be available"* and *"Invalid information must produce an error,"* as past dates are not valid/available for new reservations. |
| **6. No rental properties populating in dropdown** | Requires More Investigation | While this blocks valid bookings, it may be a test environment or database seeding issue (no sample rentals loaded in the local DB) rather than a frontend code defect. |
| **7. Search bar on Home page is partially obscured/clipped** | Product Defect | Functional/UI defect—an input element rendered on the Home page is visually cut off at the top, making it unusable. |
| **8. No confirmation toast/message after booking** | Requested Change | The requirements do not specify a confirmation toast or notification banner. While good UX practice, adding one is an enhancement request rather than a requirement failure. |
| **9. Nothing on Home page except the search bar** | Requested Change | The requirements do not define specific Home page content (e.g., featured listings or welcome text). Adding marketing/landing content is a feature request. |
| **10. Users can book dates in the far-flung future (e.g., 2043)** | Requested Change | The requirements limit reservation *length* (1–31 nights), not how far in advance a booking can be made. Restricting future booking windows requires a new business rule. |
</details>

## Step 2: Write a Defect Report

Choose **one product defect** from Step 1 and write a complete defect report.

Include:

- Unique identifier
- Title
- Date reported
- Reporter
- Application or feature
- Test environment
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Priority
- Initial status
- Related requirement
- Supporting evidence that should be attached

Your steps should be detailed enough for another person to reproduce the problem.

<details>
<summary>Defect report template</summary>

| Field | Information |
| :--- | :--- |
| **Defect ID** | DEF-001 |
| **Title** | Add Booking form displays a single "Date" input instead of separate Check-in and Check-out date fields |
| **Date Reported** | 2026-12-11 |
| **Reporter** | QA Tester - Oliver Warlick |
| **Application or Feature** | North Vacation Booking — Add Booking (`/bookings/add`) |
| **Test Environment** | Localhost (`http://localhost:5173/bookings/add`), Google Chrome (Desktop, 100% zoom) |
| **Preconditions** | The North Vacation Booking web application is running locally and accessible via browser. |
| **Steps to Reproduce** | 1. Open Google Chrome and navigate to `http://localhost:5173`.<br>2. Click on **Add Booking** in the top navigation bar (navigates to `/bookings/add`).<br>3. Inspect the form fields under the **Book a Stay** heading.<br>4. Attempt to select both a check-in date and a check-out date for a multi-night stay. |
| **Expected Result** | The form displays separate **Check-in Date** and **Check-out Date** fields, validates that check-in occurs before check-out, and enforces a reservation length of 1–31 nights. |
| **Actual Result** | The form renders only a single **Date** input field (`mm/dd/yyyy`). Users cannot specify a checkout date or stay duration, and the system submits a single date without validating length of stay. |
| **Severity** | Critical |
| **Priority** | Urgent |
| **Status** | Open |
| **Related Requirement or Test Case** | Requirement: *"A reservation may last 1–31 nights."*<br>Requirement: *"Check-in must occur before checkout."* |
| **Supporting Evidence** | Screenshot of `/bookings/add` showing single `Date` field (`evidence/image_da8be2.png`) and screenshot of `/bookings` showing saved reservation with only one date (`Rental: Date: 2043-07-10 Guests: 1`, `evidence/image_da8c9b.png`). |

![Add Booking Form Defect](evidence/image_da8be2.png)
![Bookings List Output](evidence/image_da8c9b.png)

</details>

## Step 3: Assign Severity and Priority

Assign a severity and priority to each product defect from Step 1.

Use the following levels:

### Severity

- **Critical:** The application or a major feature cannot be used.
- **High:** A major feature does not work correctly.
- **Medium:** A feature works, but it has a significant problem or workaround.
- **Low:** The problem has a small effect on normal use.

### Priority

- **Urgent:** Fix immediately.
- **High:** Fix before the next release.
- **Medium:** Fix when higher-priority work is complete.
- **Low:** The fix may be postponed.

Explain why you selected each severity and priority. Remember that severity describes the defect’s impact, while priority describes how soon it should be fixed.

<details>
<summary>Severity and priority table</summary>

| Defect | Severity | Priority | Explanation |
| :--- | :--- | :--- | :--- |
| **Single "Date" field instead of Check-in & Check-out** | Critical | Urgent | **Severity:** Core booking functionality cannot fulfill the primary business rule (1–31 night stays). **Priority:** Must be fixed immediately because database schemas and form logic depend on two dates. |
| **Bookings created without selecting a rental property** | Critical | Urgent | **Severity:** Users can submit orphan reservations tied to no property, corrupting booking records. **Priority:** Must be fixed immediately before any further testing or release. |
| **Guest count allows >12 guests (e.g., 1,000)** | High | High | **Severity:** The booking feature works, but input validation fails completely on a core constraint (1–12 guests). **Priority:** High—must be fixed before the next release to prevent invalid capacity bookings. |
| **No $50 cleaning fee applied or displayed** | High | High | **Severity:** A major requirement (mandatory $50 fee per reservation) is missing from the booking workflow. **Priority:** High—direct financial/business requirement that must be in place before release. |
| **Users can book dates in the past** | High | High | **Severity:** Form validation fails to block impossible dates, allowing invalid historical reservations. **Priority:** High—should be resolved alongside date-field validation prior to release. |
| **Search bar on Home page is partially obscured** | Medium | Medium | **Severity:** The search input is visually cut off and difficult/impossible to read, though users can still navigate directly to *Add Booking* and *Bookings* as a workaround. **Priority:** Medium—fix after core booking validation defects are resolved. |
</details>

## What to Submit

1. Create and initialize a GitHub repository.
2. Commit and push your work to the repository.
3. Make sure the repository is public. Private repositories will not receive credit.
4. Submit the URL on canvas

## AI Transparency

AI was used to help create portions of this file and to clean up its writing and formatting.
