# Procurement Opportunity Registry

This context describes procurement notices collected from external sources and the opportunities the organization may pursue.

## Language

**Opportunity**:
A procurement or grant opportunity that the organization may pursue and about which one or more Bidding Events may be published.
_Avoid_: Listing, record, Bidding Event

**Bidding Event**:
A publication that creates, changes, awards, or withdraws an Opportunity and is considered independently from other publications about that Opportunity.
_Avoid_: Bidding type, notice type, Opportunity

**Bidding Event Type**:
The Tender, Modification, Award, or Cancellation category assigned to a Bidding Event.
_Avoid_: Bidding type, notice type

**Tender**:
The initial Bidding Event that publishes an Opportunity, including a grant opportunity.
_Avoid_: Initial Opportunity

**Modification**:
A Bidding Event that changes a previously known Opportunity deadline or amount.
_Avoid_: Mod, update

**Award**:
A Bidding Event that announces the result of a procurement process.
_Avoid_: Result

**Cancellation**:
A Bidding Event that withdraws a previously published Opportunity.
_Avoid_: Withdrawal

**Addressable Bidding Event**:
A Bidding Event that meets or exceeds the organization's addressability threshold.
_Avoid_: Relevant listing, accepted record

**Uncertain Bidding Event**:
A Bidding Event that does not match a hard exclusion but scores below the organization's addressability threshold.
_Avoid_: Watchlist Event, deferred Opportunity

**Excluded Bidding Event**:
A Bidding Event that matches a hard exclusion rule regardless of its addressability score.
_Avoid_: Unaddressable Opportunity, rejected Event

**Technical Area**:
A subject-matter category assigned to a Bidding Event using the organization's taxonomy.
_Avoid_: Addressability criterion, industry code

**Unclassified**:
The Technical Area outcome for a Bidding Event when no taxonomy label meets the deterministic match threshold.
_Avoid_: Other, closest match

**Addressability Assessment**:
The evaluation of a Bidding Event against business criteria such as value and Client to assign Addressable, Uncertain, or Excluded.
_Avoid_: Technical Area Classification, relevance

**Minimum Value Floor**:
The minimum known Opportunity value required for a specific Source and Client. A known positive value below this floor is a hard exclusion; zero, null, and missing values are treated as unknown.
_Avoid_: Addressability threshold, score threshold

**Client**:
A buying organization that issues or owns an Opportunity, corresponding to the OCDS buyer. Funders and procuring or implementing entities are distinct when identified.
_Avoid_: Customer, source, website

**Source**:
An external website or API from which Opportunities are collected.
_Avoid_: Client, portal

**Source Opportunity Identifier**:
An identifier assigned by a Source to the Opportunity shared by its related Bidding Events.
_Avoid_: Bidding Event identifier, internal record identifier

## Addressability Scoring Contract

The same deterministic fit scoring applies to every Source and Client. Source- and Client-specific configuration may vary the Minimum Value Floor and add structured hard exclusions, but value is a gate and never contributes to the fit score. Before scoring, a Bidding Event with a known due date at or before the scan time is Excluded. Events without a known due date remain eligible. Expired historical events remain stored but are omitted from registry results, facets, and email digests.

TED Client scope is restricted to DG AGRI, DG CLIMA, DG ECHO, DG CINEA, DG GROW, DG IDEA, DG REA, DG INTPA, DG DEV, DG ENEST, DG MENA, and DG TRADE. A TED notice is in scope only when at least one localized buyer name contains the configured Directorate-General code as a complete token.

TED has a Minimum Value Floor of €1,000,000. The floor applies when the Source publishes a known positive EUR procedure estimate. A missing value remains eligible for fit scoring, and a value published in another currency is not compared to the EUR floor without an authoritative conversion.

dgMarket is restricted to MCC and country Millennium Challenge Account Clients. It scans both the general dgMarket search and the MCC-branded MCCDGMarket portal, then merges exact matching dgMarket notice IDs before processing. Both Clients have a $500,000 Minimum Value Floor for known positive USD values. Missing, zero, and non-USD values remain eligible for fit scoring.

FMO Open Tenders has FMO as its Client and a €500,000 Minimum Value Floor for known positive EUR maximum-budget values. Missing, zero, and non-EUR values remain eligible for the same shared fit scoring as every other Source.

EIB Procurement has EIB as its Client and a €500,000 Minimum Value Floor for known positive EUR values enriched from linked official TED notices. The procedure estimate is authoritative; same-currency lot estimates are summed only when the procedure estimate is absent. Missing, zero, and non-EUR values remain eligible for the same shared fit scoring as every other Source.

EBRD GEP SMART (Source ID `ecepp`, formerly the ECEPP portal) has EBRD as its Client and procuring entity. Only events with a known response deadline after the scan time, a status that is not withdrawn, closed, awarded, or completed, and consultancy evidence are in scope: an EBRD `PR` consultant-selection reference, a Consultancy category, or advisory-related title or description text. A positive GEP event value or the stated Event Cost Estimate is the Opportunity value. Known positive EUR and USD values each have a 250,000 Minimum Value Floor. Missing, zero, and other-currency values remain eligible for shared fit scoring.

SIMAP has Swiss-SDC/SECO as its Client and covers service tenders returned by the public publication API whose procurement-office names establish SDC or SECO ownership. Known positive CHF values have a CHF 1,000,000 Minimum Value Floor. The public pre-award API does not currently expose an estimated contract value, so missing values remain eligible for shared fit scoring.

FCDO Jaggaer is split into two Sources. The public Source covers FCDO Services competitions and early-market-engagement activities and has a £250,000 Minimum Value Floor for known positive GBP values. Market engagement is labelled explicitly even when it is not a call to competition. The Source excludes goods, frameworks, and call-downs. The future authenticated Source covers technical-assistance framework opportunities addressed to FCDO or approved framework buyers and has no Minimum Value Floor; invitation-only records require login and Google Authenticator and are not inferred from public pages.

GSA eBuy covers MCC, DFC, USTDA, and DOS only, within the authenticated account's contract categories. DOS includes GSA-issued requests when the agency name is General Services Administration, the code is `47`, and the title contains the bounded word `DOS` or phrase `Department of State`, case-insensitively; agency scope is rechecked against details. No description phrase or email-domain restriction is required for this exception. MCA is outside scope. Known positive USD values have a $500,000 Minimum Value Floor for DOS, MCC, and DFC and a $250,000 floor for USTDA. The active-request API does not publish an authoritative Opportunity estimate; missing values remain eligible for shared fit scoring, and quoted prices, entire program budgets, and numbers in attachments are not substituted. RFIs are labelled as requests for information, and only explicit Source evidence establishes amendments or cancellations.

Assessment proceeds in this order:

1. Apply hard exclusions. A known positive value below the applicable Minimum Value Floor is Excluded without fit scoring. Zero, null, and missing values are treated as unknown, so they do not trigger the value exclusion. Source-specific structured evidence may also exclude an event. For SAM.gov, a known PSC outside the `R` Professional, Administrative and Management Support Services category or a manufacturing NAICS code is excluded; a missing PSC remains eligible.
2. If the event is not excluded, score each evidence category at most once:

| Evidence | Score |
| --- | ---: |
| Inclusive baseline for every non-excluded event | +2 |
| Title or description contains one or more DAI-Fit terms | +2 |
| Title or description contains one or more Miss-Fit terms | −2 |

The DAI-Fit terms are: `advisory`, `analytics`, `capacity building`, `climate`, `consultancy`, `consultant`, `consulting`, `digital`, `economic growth`, `education`, `environment`, `financial advisory`, `fragile states`, `global health`, `governance`, `implementation support`, `institutional strengthening`, `management consulting`, `market systems`, `monitoring evaluation and learning`, `partnerships`, `policy`, `private sector`, `professional services`, `project design`, `public financial management`, `public sector`, `resilience`, `sustainable business`, `technical assistance`, `training`, and `WASH`.

The Miss-Fit terms are: `infrastructure`, `air conditioning`, `roof`, `bathroom`, `pipe`, `chiller`, `installation`, `renovation`, `kitchen`, `goods`, `supplies`, `equipment`, `vehicles`, `hardware`, `furniture`, `materials`, `computers`, `manned guarding`, `security guarding`, `guarding services`, `security services`, `close protection`, `medical insurance`, `health insurance for`, `group insurance`, `accidental insurance`, `life insurance`, `travel insurance`, `cleaning services`, `janitorial`, `catering services`, `canteen`, `landscaping`, `gardening services`, `pest control`, `waste collection`, `vehicle hire`, `vehicle rental`, `car rental`, `fleet management`, `chauffeur`, `travel management`, `removal services`, `relocation services`, `furniture supply`, `office supplies`, `stationery`, `residential lease`, `building maintenance`, `facilities management`, `air conditioning maintenance`, `supervision`, `construction`, `architecture`, `architectural`, `engineering`, `engineer`, `visa`, `embassy`, `maintenance`, `irrigation`, and `drainage`.

Term matching is case-insensitive against the normalized Opportunity title and description. Multiple terms in one category do not compound its score; DAI-Fit and Miss-Fit evidence are independent and can both match.

After hard exclusions, a fit score of 2 or more is **Addressable** and appears on the Marked page. A lower score is **Uncertain** and appears on the Unmarked page. The inclusive baseline defaults every non-excluded event to Addressable; only Miss-Fit evidence without DAI-Fit evidence moves it below the threshold.

| DAI-Fit evidence | Miss-Fit evidence | Final score | Outcome |
| --- | --- | ---: | --- |
| No | No | 2 | Addressable (Marked) |
| Yes | No | 4 | Addressable (Marked) |
| No | Yes | 0 | Uncertain (Unmarked) |
| Yes | Yes | 2 | Addressable (Marked) |
