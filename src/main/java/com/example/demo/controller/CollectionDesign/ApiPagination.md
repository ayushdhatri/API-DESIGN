### API Pagination

Standard response shape (opaque Base64 cursor, `null` when `has_more` is `false`):
{
"data": [...],
"pagination": {
"next_cursor": "asdfakeke_132",
"has_more": true
}
}

### Offset Pagination
- Tells the DB how many rows to skip (`OFFSET`) and how many to return (`LIMIT`).
- Good for small datasets or UIs that require jumping to arbitrary pages (e.g., "Page 5").
- Two main problems:
    1. **Poor performance on large datasets — O(N):** Even with an index, the DB scans and discards all `OFFSET` rows linearly before returning results. Deep pages become slow.
    2. **Data drift on frequently changing collections** (feeds, messages, transactions):
        - New inserts shift rows down → **duplicate rows** on the next page.
        - Deletions shift rows up → **skipped/missing rows**.

### Cursor-Based (Keyset) Pagination
- Uses the last returned item's value(s) in a `WHERE` clause + `LIMIT` to jump straight to the next batch via a B+ tree index — **O(log N)** regardless of page depth.
- **Requirements:** Needs a unique tie-breaker (e.g., `(created_at, id)`) and a matching composite index so rows with identical timestamps/prices aren't skipped.
- **Best for:** Sequential browsing / infinite scroll (Next/Previous) on large, frequently updated datasets.
- **Limitation:** Cannot jump to an arbitrary page number (no random page access).