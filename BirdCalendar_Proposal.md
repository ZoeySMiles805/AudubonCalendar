# BirdCalendar: A Seasonal Birding Guide for San Luis Obispo County

**Project proposal — working draft**

## Project overview

BirdCalendar will turn bird observation records into an accessible seasonal guide for San Luis Obispo County, California. Its central question is simple: **when is a particular bird typically reported in the county, and where might someone look for it?** The proposed website will allow a user to search for a species and view an approximately weekly calendar of its occurrence in community-submitted checklists. Over time, the calendar can be paired with habitat information and links to local birding locations, connecting the question of when a bird is reported with practical ideas about where to go.

The project draws on two complementary resources. The county extract of the eBird Basic Dataset provides the observations and checklist information needed to examine seasonal reporting. The Morro Coast Audubon Society's *The Birds of San Luis Obispo County* checklist offers local context and visual inspiration for presenting a county bird calendar. The project will build its own analysis and website while reviewing attribution and reuse permissions for each source. The result is intended to complement existing birding resources and help users explore patterns, not promise sightings or replace field guides.

## Background and need

San Luis Obispo County contains a variety of coastal and inland habitats, and birds can vary in how often they are reported over the course of a year. A person planning a birding trip may know the name of a species but not when to look for it, whether it is reported throughout the year, or what habitats and sites might be useful starting points. Printed checklists communicate seasonal patterns compactly, but a digital tool can add search, explanatory text, sample sizes, and links to other resources.

The available eBird extract makes this possible at a meaningful local scale. It contains a large collection of bird observations as well as a separate sampling-event file. The latter is especially important: records of a bird must be interpreted in relation to the checklists submitted during the same period. Counting observations alone would tend to mix bird occurrence with changes in the number of people submitting lists. BirdCalendar will therefore use complete checklists as the initial basis for a more interpretable measure of seasonal reporting.

The project also responds to a practical communication challenge. A large dataset is not automatically useful to a visitor who wants a quick answer. BirdCalendar will translate analytical results into a clear species calendar while retaining enough context for a user to understand what the colors or values mean. A transparent methods page will explain the data, the analysis period, and the limitations behind the display.

## Goals and research questions

The first goal is to establish a reproducible R workflow that reads the local source files, checks their quality, preserves the original data, and produces analysis-ready tables. The second is to estimate how frequently each species is reported on complete checklists in approximately weekly portions of the year. The third is to communicate those patterns through a searchable, visually approachable website. A later goal is to connect the calendar to suitable local habitat and location resources, subject to data quality and source permissions.

The proposed work will address these questions:

1. How does the proportion of complete checklists reporting a species change throughout the year?
2. How much checklist coverage supports each portion of the calendar, and where are the data sparse?
3. How do results change when the analysis period or other reasonable filters change?
4. How can local habitat and location information help visitors use the calendar responsibly?

The initial geographic scope is San Luis Obispo County. The starting time period remains a decision: the dataset spans many years, and older observations may describe a different combination of bird distribution, observer behavior, and sampling effort. The first analysis will inspect annual coverage before choosing and documenting a time window for a public version.

## Data sources and preparation

The primary quantitative source is the San Luis Obispo County eBird Basic Dataset download, including its observation file, sampling-event file, accompanying metadata, and terms of use. The observation file identifies birds reported on checklists; the sampling file describes checklist events and whether all species observed were reported. The project will preserve the downloaded files unchanged and create separate processed outputs. The accompanying data documentation will guide interpretation of fields, protocols, and permitted reuse.

The initial cleaning process will select relevant columns, parse observation dates, inspect missing identifiers and dates, and check for duplicated sampling-event identifiers. Observation records will be matched to sampling events through their checklist identifiers. The primary calculation will retain complete checklists with valid dates within the chosen analysis window and species-level observation records linked to those checklists. Multiple records of the same species on the same checklist will be counted once for the basic reporting measure. Diagnostics will summarize record categories and checklist protocols so that decisions about unusual or uncertain records can be made deliberately.

The Morro Coast Audubon checklist will serve as an initial local reference for the range of species and the familiar calendar-style presentation. Differences between the source list and eBird taxonomy or species names will be reviewed rather than assumed to be errors. Habitat and location material may be added from relevant local guides and eBird hotspot links after the particular resources, attribution requirements, and permissions have been confirmed. The present proposal does not assume that guide text, images, or location descriptions may be republished without permission.

## Analytical approach

The core measure for a species and calendar interval will be:

**Reporting frequency = (number of complete checklists reporting the species ÷ number of complete checklists submitted) × 100.**

Both the numerator and the denominator will use the same county, date window, checklist eligibility rules, and calendar interval. For example, if a species appears on 20 of 100 eligible checklists in an interval, its reporting frequency is 20%. This describes the share of those submitted checklists that reported the bird. It is not an estimate of population abundance or a guaranteed chance that a person will see the bird on a future outing.

The starter workflow groups days into 52 approximately weekly intervals using day of year. The last interval is longer, and dates after February shift slightly between leap and non-leap years. This provides a transparent starting point; the final website may adopt different calendar boundaries after inspection. The denominator will be retained alongside every frequency. An interval with eligible checklists but no reports will have a zero frequency, while an interval with no eligible checklists will be treated as missing rather than zero.

Analysis will begin with coverage by year and interval, checklist protocols, missing fields, and the distribution of species records. The project will then inspect selected common, seasonal, and infrequently reported species to see whether the resulting curves make sense in the context of the available sources. Shared group checklists, uneven observer effort, geographic concentration, identification quality, exotic records, and changing taxonomy require particular attention. The starter script counts sampling-event IDs individually and does not yet resolve shared checklists or apply effort filters; the project will assess whether adjustments are appropriate before using the summaries publicly.

## Website design and features

The planned website will give users a simple route from a question to a seasonal answer. A searchable species dropdown will lead to an individual species view with a calendar showing relative reporting frequency throughout the year. The calendar may use a color scale or another visual encoding inspired by the printed local checklist, refreshed for a digital screen. Users should be able to understand the pattern without interpreting raw observation tables, while still being able to access the underlying percentages and checklist counts.

Each species page should identify the bird by common and scientific name, explain the calendar's meaning, and provide the sample sizes or a clear path to them. A methods or about page will state the data source, geographic scope, analysis period, update date, and known limitations. The design should be usable on phones as well as computers, with readable contrast, keyboard-accessible controls, and labels that do not depend on color alone.

A subsequent stage will add the “where” dimension. Species pages could include concise habitat descriptions and links to relevant local birding locations or eBird hotspots. Location details, access information, and species lists should be checked against their sources and updated or attributed as required. Location-specific seasonal frequencies are a possible extension, but only where a sufficient number of eligible checklists and appropriate access to data support meaningful interpretation. The initial deliverable does not depend on building every location feature.

## Implementation plan and deliverables

Work will proceed in four flexible phases. First, the source files will be organized and inspected, and the checklist joining and eligibility rules will be documented. Second, the R workflow will produce quality checks, annual coverage summaries, and species-by-week reporting tables. Decisions about the public date window, shared checklist handling, sparse data, and taxonomy will be made from these results. Third, a website prototype will connect a species selector to the processed calendar table and add explanatory material. Fourth, the prototype will be tested, revised, and prepared for publication after source terms and hosting are settled.

Expected deliverables are: an organized RStudio project; a documented, repeatable cleaning and analysis script; processed tables with species frequencies and checklist denominators; diagnostic summaries; a website prototype; and an explanation of the data and methods for users. The accompanying starter project establishes the R structure and a first-pass calculation. The website itself, final analysis settings, and publication arrangements remain future work.

## Evaluation, limitations, and responsible use

The analysis will be evaluated by checking whether each species numerator is no greater than the corresponding denominator, confirming that zero and missing intervals are represented correctly, and tracing a sample of calculated counts back to the source files. Coverage will be inspected across years and calendar intervals, and results will be compared with the local checklist as a reasonableness check. Website evaluation should include testing the search, calendar, accessibility, mobile layout, and clarity of explanations with prospective users.

The data represent the behavior of birds and observers together. Popular places and convenient times may be sampled more often; some birds are easier to detect or identify than others; checklist effort varies; and a reporting pattern may change when the analysis window changes. Infrequently reported species and low-sample intervals deserve particular care. The site will state these limits in plain language and expose enough information for users to judge how much evidence supports a pattern.

Before release, the project will review eBird's applicable terms, required attribution, and any restrictions on sharing derived or detailed data. It will also review the terms for local guide materials and consider whether showing precise information about sensitive species could create risks. A maintenance plan should record the source version, analysis settings, update process, and person responsible for checking links and source permissions.

## Expected outcome

BirdCalendar will provide a practical, locally focused way to explore seasonal bird reporting while demonstrating a transparent path from raw community observations to a public-facing resource. Its first milestone is a trustworthy, understandable data workflow; the later website will make that work useful to birders through a searchable calendar and carefully sourced local context. The project can grow as data quality, permissions, and user feedback support additional features.
