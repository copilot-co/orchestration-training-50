---
title: "Purchasing: receive stock against a purchase order"
labels: [purchasing, needs-decision]
---

Implement receiving only after the purchasing owner approves a receiving policy (issue 05) and a
plan based on it is reviewed. Route stock movements through the Inventory service. Inventory owns any schema migration
to reference purchase orders from its adjustment ledger. Add transaction, retry, and ledger tests.
