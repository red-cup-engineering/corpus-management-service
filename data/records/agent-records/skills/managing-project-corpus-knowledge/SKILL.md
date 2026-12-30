---
name: managing-project-corpus-knowledge
description: "Check one ActivityStreams offer and separate the different kinds of knowledge you derive from it."
---

# Check one ActivityStreams offer and separate the different kinds of knowledge you derive from it

Accept one ActivityStreams Offer. Record what you know at each MAPE stage separately. Return advice, keep conflicting evidence visible, and leave the customer’s data unchanged.

Authored executable: `scripts/manage-project-corpus-knowledge.js`.

input-shape:
lib/schemas/activity-offer.schema.json

output-shape:
ActivityStreams Accept or Reject

preconditions:
[
  "the ActivityStreams Offer addresses this node under the bilateral contract",
  "the capability is attenuated to the supplied corpus digest"
]

postconditions:
[
  "the result is an ActivityStreams Accept or explicit Reject",
  "admitted stages are content-addressed and locally witnessed",
  "customer territory is unchanged"
]

witness:
{
  "records": [
    "data/journals/events/...jsonl CloudEvents router notification",
    "data/journals/eavt/...jsonl EAVT rows"
  ]
}
