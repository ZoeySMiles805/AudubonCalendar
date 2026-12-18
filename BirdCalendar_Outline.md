# BirdCalendar: Detailed Proposal Outline

## I. Project overview
- Introduce BirdCalendar as an interactive seasonal bird calendar for San Luis Obispo County, California.
- Explain the central question: when are bird species reported, and where might people look for them?
- Describe the intended product: an accessible, searchable website informed by the county eBird Basic Dataset and the Morro Coast Audubon Society's county checklist and location resources.

## II. Need and purpose
- Explain the value of local seasonal guidance for beginning and experienced birders.
- Identify the challenge of translating millions of observations into interpretable information.
- Present the project as a complement to existing guides, not a guarantee of sightings or a replacement for field identification.

## III. Goals and guiding questions
- Build a reproducible workflow to clean and examine county observations and checklists.
- Estimate species reporting frequency in approximately weekly intervals.
- Help users select a species, see its seasonal pattern, and explore relevant habitats or locations.
- Ask how sampling effort, year, geography, and the choice of time window affect patterns.

## IV. Data and source materials
- Describe the October 2026 eBird Basic Dataset county download, its observation and sampling files, and related metadata and terms.
- Explain the importance of complete checklists and sampling-event identifiers.
- Describe the Morro Coast Audubon Society's Birds of San Luis Obispo County checklist as a design and local-context reference; assess permission before reproducing its content.
- Identify missing or future inputs, including any agreed location guide and whether it may be reused.

## V. Data preparation and analysis
- Preserve raw files, select necessary columns, validate dates and IDs, and report missingness and duplicates.
- Join observation records to complete sampling events, count each species once per checklist, and define a calendar bin and analysis period.
- Calculate the number and percentage of complete checklists reporting a species in each bin; display the denominator.
- Explain the difference between zero reports and no sampling, and examine sparse periods, historical coverage, effort and shared checklists.
- Compare representative outputs against source records and the local checklist; document unresolved taxonomy or data-quality issues.

## VI. Website concept and user experience
- Provide a searchable species selector and individual seasonal calendar with plain-language explanation and sample sizes.
- Draw visual inspiration from the printed checklist while refreshing its design for screens.
- Plan habitat notes, locations and eBird hotspot links when sources and permissions are confirmed; consider location-specific summaries only when data support them.
- Build accessible navigation, mobile-friendly layouts and source attribution into the design.

## VII. Implementation and deliverables
- Organize an RStudio project into raw data, scripts, processed outputs, diagnostics and a future website directory.
- Deliver a documented analysis workflow and reproducible intermediate tables, followed by a prototype and tested website.
- Identify decisions needed before publication, including date window, shared checklist treatment, low-sample thresholds, location content and hosting.

## VIII. Evaluation, limitations and ethics
- Validate calculation logic and representative records, examine coverage, and test with intended users.
- Explain reporting frequency, observer and habitat biases, incomplete detectability and uneven effort.
- Review source terms, attribution, sensitive-species handling, accessibility and maintenance needs.

## IX. Phases and expected outcome
- Phase 1: acquire and inspect data; phase 2: clean and analyze; phase 3: prototype the calendar; phase 4: test, revise and prepare for release.
- Describe a successful result as a usable, transparent local birding resource with a documented and maintainable analytical foundation.
