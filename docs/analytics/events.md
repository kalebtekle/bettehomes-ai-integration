
---

## 5️⃣ docs/analytics/events.md

```yaml
listing_created:
  properties:
    - listing_id
    - user_id
    - plan_type

description_requested:
  properties:
    - listing_id
    - language

description_generated:
  properties:
    - listing_id
    - language
    - model