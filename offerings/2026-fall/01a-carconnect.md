# Assignment 1a · Design CarConnect

[Fall 2026](README.md) · [Module 1](../../module1/) · [Database diagram videos](../../videos.md#1-read-a-database-diagram)

CarConnect brings together vehicle owners, dealers and buyers. A car can
change hands several times, two people can buy it together, and a listing
can expire without a sale. Design a database that can reconstruct each
vehicle's ownership history and show which professionals assisted each deal.

## Business rules

**Vehicles and dealerships.** Every vehicle has an immutable, globally
unique VIN. Record its make, model, model year, factory color and factory
trim. Each vehicle sits at exactly one dealership lot at a time. A dealership
may store any number of cars, including none. Record its `DealershipID`,
legal name, lot address and franchise brand, if any.

**Ownership and transfers.** Every vehicle has at least one owner at any
given time. Only a sale changes ownership. Each sale records
`TransactionID`, `SaleDate` and `SalePrice`. Record all buyers on the sale.
Infer the sellers from the immediately preceding sale of that vehicle.
Multiple buyers may purchase jointly, and each buyer may participate in
many transactions.

**Listings.** An owner can advertise a vehicle. A vehicle can have zero or
more listings over its life. Record `ListingID`, `DatePosted`, `AskingPrice`
and status (`Active`, `Withdrawn`, `Expired` or `Sold`). Each listing has
exactly one seller-side agent. A listing can lead to at most one sale, and
a sale can be associated with at most one listing.

**Agents.** A licensed dealer or private broker manages a listing on the
seller's behalf. Record that role on the listing. A buyer-side agent is
optional and recorded only on a completed sale. A person or firm may take
different roles in different deals, but may never represent both parties
in the same sale.

## What to produce

1. Draw an entity-relationship diagram showing the entities, attributes, relationships and minimum and maximum cardinalities.
2. Translate the diagram into relational tables. Mark primary and foreign keys and show how you enforce the cardinalities. Check for orphan listings, conflicting ownership histories and vehicles assigned to multiple lots at once.

You can use [ERDPlus](https://erdplus.com/) or another diagramming tool.
If you generate tables automatically, check the keys and optional
relationships against your business rules before turning in the diagram
and schema.

## Optional ten-minute oral practice

Use your own diagram and schema. Explain why each key belongs where you
put it. Walk a partner through the rows you would record if two buyers
jointly purchased a listed car. Have your partner change one requirement,
then explain which tables and constraints you would revisit.

[Previous · Setup](00-setup.md) · [Next · Read the Music database](01b-music.md)
