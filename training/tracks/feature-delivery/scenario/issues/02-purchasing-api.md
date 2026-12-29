---
title: "Purchasing: suppliers and purchase order API"
labels: [purchasing]
---

Implement supplier and purchase order creation, retrieval, and valid status transitions for AC1 to
AC3. Use a Purchasing module with its own tables and migrations. Do not implement receiving until
the purchasing owner explicitly approves a policy from issue 05. Do not write directly to
Inventory tables.

Add service and HTTP tests, including invalid transitions and validation failures. The shared
contract must be accepted first.
