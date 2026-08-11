# Fast-Load & Fast-Query

A study and analysis of Goetz Graefe's 2009 paper **"Fast Loads and Fast Queries"**, which addresses the trade-off between fast data loading and efficient query processing in analytical databases.

## 📌 Overview

Modern analytical databases need to handle two competing requirements:

- **Fast data loading** — quickly ingest large amounts of data.
- **Fast query processing** — efficiently search and analyze the loaded data.

Traditional heap-only loading provides very high loading speed but can result in slow queries due to full table scans. On the other hand, maintaining traditional indexes improves query performance but introduces additional read/write operations and slows down data loading.

The paper proposes **Zone Filters** and **Zone Indexes** as lightweight structures that are automatically created during data loading. They aim to provide near-indexed query performance while preserving the high loading speed of heap-based loading.

## 💡 Key Ideas

The paper introduces two lightweight structures:

1. **Zone Filters**
2. **Zone Indexes**

### Zone Filters

Zone filters summarize the data stored in each zone and help determine which zones may contain records relevant to a query.

They include:

- Multiple extreme values
- Bit-vector filters

#### Multiple Extreme Values

Instead of storing only one minimum and maximum value, zone filters can maintain the `m` smallest and `n` largest unique values within each zone.

#### Bit-Vector Filters

Bit-vector filters provide compact summaries of the values present in a zone. They are particularly useful for equality queries and randomly distributed values.

The main purpose of a zone filter is:

> **Determine which zones can be skipped and which zones need to be examined.**

---

### Zone Indexes

Zone indexes are small, localized indexes maintained within individual zones.

Their purpose is to quickly locate records **inside a relevant zone** after the zone filter has identified that the zone may contain matching data.

The query process is:

```text
Query
  ↓
Zone Filter
  ↓
Identify relevant zones
  ↓
Zone Index
  ↓
Locate matching records
