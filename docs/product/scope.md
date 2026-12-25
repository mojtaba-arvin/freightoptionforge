# Product scope and boundaries

## Scope statement

FreightOptionForge focuses on international freight decision support. Its product concept compares routes and carriers, evaluates costs and transit times, and accounts for customs, port constraints, and shipment risks.

The scope below describes capability areas and boundaries to validate. It is not an implementation plan or architecture decision.

## Included capability areas

### Route and carrier alternatives

- Compare plausible route alternatives for a shipment context.
- Present relevant carrier alternatives where comparable information is available.
- Make the basis and coverage of each comparison visible.
- Identify when information is incomplete or options are not directly comparable.

### Cost and transit trade-offs

- Present freight-cost information and relevant assumptions.
- Compare transit-time expectations while exposing uncertainty and data freshness.
- Make trade-offs between cost, time, and operational constraints understandable.
- Avoid implying that a quoted price or estimated duration is guaranteed.

### Customs and port constraints

- Surface customs-related requirements or constraints relevant to an option.
- Represent port conditions and operational limitations where reliable information is available.
- Make unresolved, jurisdiction-specific, or shipment-specific requirements visible.
- Avoid presenting the product as a customs authority or legal compliance service.

### Shipment-risk context

- Surface shipment-specific operational risks for human review.
- Distinguish observed conditions from estimated or inferred risk.
- Explain the evidence and uncertainty behind a risk indicator.
- Keep the final freight decision with an accountable user.

## Explicit exclusions and boundaries

- **Freight forwarding:** the product is not represented as a freight forwarder or logistics operator.
- **Carrier operation:** it does not operate vessels, aircraft, trucks, or other transport services.
- **Booking and execution:** automated booking, payment, dispatch, customs filing, and shipment execution are not established as product scope.
- **Customs brokerage or legal advice:** the product does not replace qualified customs brokers, legal counsel, or official authorities.
- **Guaranteed outcomes:** no guarantee of savings, delivery time, route availability, compliance, or risk elimination is claimed.
- **Unreviewed consequential choices:** the product does not autonomously commit a shipper to a route, carrier, or contract.

## Trust and data requirements to validate

- Source, freshness, and coverage of cost and transit information.
- Comparability of carrier quotations and included service components.
- Geographic and jurisdictional limits of customs and port information.
- Visibility into missing, stale, conflicting, or uncertain data.
- Shipment confidentiality and commercial-data access boundaries.
- Human review and accountability for freight selection.

These are requirements to investigate, not claims that a particular control or compliance posture has already been implemented.

## Open boundaries

The initial trade lanes, shipment categories, geographic scope, user segment, required data coverage, comparison criteria, commercial model, and expected decision cadence remain unresolved. They should be narrowed through direct discovery rather than assumed in product documentation.
