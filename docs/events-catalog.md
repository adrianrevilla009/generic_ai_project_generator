# Domain Events Catalog

This is the single source of truth for every domain event published in
{{PRODUCT_NAME}}. Update this file in the same pull request that introduces
or changes an event. Naming convention: PascalCase, past tense, describing
a fact that happened.

## Format per entry
```
### <EventName> (v<version>)
- Producer: <service>
- Consumers: <service(s), or "none yet">
- Emitted when: <trigger>
- Payload schema:
  {
    "event_id": "uuid",
    "aggregate_id": "uuid",
    "event_type": "<EventName>",
    "version": <int>,
    "occurred_at": "ISO-8601 timestamp",
    "payload": { ... event-specific fields ... },
    "metadata": {
      "correlation_id": "uuid",
      "causation_id": "uuid",
      "user_id": "uuid"
    }
  }
```

---

## Planned Events (to be implemented with each service's first version)

**The events below are a worked example of the pattern, kept from the
original nutrition-tracking instantiation of this template.** Replace them
with your own domain's events once `DOMAIN-SETUP.md` sections 1-2 are done
— keep the same shape (producer, consumers, trigger, payload) for each.

### UserRegistered (v1)
- Producer: identity-service
- Consumers: {{core-service}} (to initialize any per-user defaults), any
  service that needs to initialize a per-user context
- Emitted when: a new user completes registration.
- Payload: `{ "user_id": "uuid", "email": "string", "registered_at": "timestamp" }`

### {{CoreEntityAction}} (v1)  — e.g. `OrderPlaced`, `EntryLogged`, `ClaimSubmitted`
- Producer: {{core-service}}
- Consumers: {{computation-service}}, analytics-service, {{ai-assistant-service}}
  (for retrieval indexing, if applicable)
- Emitted when: {{the primary write action of your domain happens}}.
- Payload: `{ "id": "uuid", "user_id": "uuid", "...": "domain-specific fields",
  "occurred_at": "timestamp" }`

### {{ReferenceItemAdded}} (v1) — e.g. `ProductAdded`, `CourseAdded`
- Producer: catalog-service
- Consumers: {{core-service}}, {{media-service}} (for matching detected items, if applicable)
- Emitted when: a new item is added to the reference/catalog data (via
  ingestion or manual curation).
- Payload: `{ "item_id": "uuid", "name": "string", "attributes": { "...": "..." },
  "source": "string" }`

### {{ComputedTargetUpdated}} (v1) — e.g. `NutritionTargetUpdated`, `CreditLimitUpdated`
- Producer: {{computation-service}}
- Consumers: analytics-service, {{ai-assistant-service}}
- Emitted when: a user's calculated or manually-set target/derived value changes.
- Payload: `{ "user_id": "uuid", "value": "...", "reason": "string",
  "effective_from": "timestamp" }`

### {{MediaAnalyzed}} (v1) — delete if the product has no media recognition
- Producer: {{media-service}}
- Consumers: {{core-service}} (to pre-fill an entry for user confirmation)
- Emitted when: an uploaded photo/video/document has been processed.
- Payload: `{ "media_id": "uuid", "user_id": "uuid",
  "detected_items": [ { "item_id": "uuid | null", "label": "string",
  "confidence": "number" } ] }`

### {{AnomalyDetected}} (v1) — e.g. `DeficiencyDetected`, `FraudSuspected`
- Producer: analytics-service
- Consumers: {{ai-assistant-service}} (to proactively surface it, if applicable)
- Emitted when: a recurring pattern or threshold breach is detected over a
  rolling window.
- Payload: `{ "user_id": "uuid", "signal": "string", "window_days": "number",
  "value": "number" }`

---

Add new entries above this line as new events are introduced. Do not remove
entries for deprecated events — mark them `Status: Deprecated` and note the
replacement instead, so historical events already in the store remain
documented.
