# Lab 4: AI-Assisted SQL Investigation

**Author:** Abraham Garriott (Technology Builder)  
**Course:** IS 3060, Fall 2026  
**Project track:** Track B, AI & Analytics

## Summary

Wasatch Outfitters Collective (WOC) tracks rentals in disconnected spreadsheets. I propose using a SQL check to flag overlapping confirmed reservations for the same piece of gear. This would give rental staff a list of bookings to review before pickup and help managers investigate the double-booking errors tracked in our [Lab 2 Tableau dashboard](https://github.com/jillian-day/KPMG-Group-2/tree/main/lab2-tableau).

## Artifacts

| Artifact | Contents |
| --- | --- |
| [SQLite prototype](#sqlite-prototype-and-test-results) | Query for identifying overlapping reservations |
| [Test results](#test-with-sample-bookings) | Verification with fictional booking records |

## What I took from Lab 4

In the SQL Murder Mystery, I started with the database diagram, used AI to draft queries, and verified the table names, filters and join keys against the schema. Adding the date, type and city helped me isolate the right report. Joining membership and check-in records narrowed the search further. One draft treated age as a field in the person table. Checking the schema showed that age belonged in the driver license table, so I revised the query to join those records.

## How it applies to WOC

The same workflow starts with a business question: Which confirmed bookings overlap for the same physical rental item? I’d use a rental booking table with one row per item reservation and a gear inventory table with one row per physical item. The booking ID identifies each reservation. The item ID connects reservations to inventory and lets staff compare reservations for the same item.

## Example prompt for an AI SQL assistant

“Write a SQLite query that returns pairs of confirmed bookings for the same item when their rental times overlap. Use booking_id, item_id, starts_at, ends_at and status from rental_booking. Return each pair once. Exclude back-to-back bookings where one ends when the other starts.”

## How staff and managers would use the results

Staff would check flagged bookings against the source records and confirm availability before contacting a customer or changing a reservation. Managers could compare confirmed conflicts over time alongside Lab 2 rental volumes. The dashboard tracks reported double-booking errors, so I’d compare those with the query’s flagged overlaps before treating them as the same metric.

## SQLite prototype and test results

This example assumes each booking covers one physical item and stores start and end times in the same time zone and sortable format. The two strict time comparisons flag overlapping windows and allow back-to-back bookings.

```sql
SELECT a.item_id, a.booking_id AS booking_a,
       b.booking_id AS booking_b
FROM rental_booking AS a
JOIN rental_booking AS b
  ON a.item_id = b.item_id
 AND a.booking_id < b.booking_id
 AND a.starts_at < b.ends_at
 AND b.starts_at < a.ends_at
WHERE a.status = 'confirmed'
  AND b.status = 'confirmed'
ORDER BY a.item_id, a.booking_id, b.booking_id;
```

## Test with sample bookings

The SQLite test used five fictional bookings. It returned one pair for SKI-01: booking 101 (9 a.m. to noon) and booking 102 (11 a.m. to 1 p.m.). It excluded the 1 p.m. back-to-back booking, an overlapping canceled booking, and an overlapping reservation for a different item.

## Checks before using WOC records

Confirm that staff use a stable ID for each physical item, agree on which booking statuses count, and check for missing or invalid time ranges. If gear needs time for inspection or cleaning between rentals, add a turnaround buffer and test it with staff. The example was tested on fictional bookings. The team would need to validate it against WOC’s actual data structure before using it in operations.

## Connection to my learning goal

I want to understand how the systems behind a business support everyday decisions. This lab helped me see how a small detail, like which table holds a field or which ID connects two records, can change what a report tells the person using it. As a future business owner, I could use the same approach to check inventory or orders and verify the results before making a decision.

[Back to the team project](https://github.com/jillian-day/KPMG-Group-2#repository-guide)
