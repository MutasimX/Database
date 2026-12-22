ERD Mapping Task: Help Desk System
- *Track:* Backend Development   Type: Individual   Time: 6-10 hours
- *Tool:* draw.io, Lucidchart or any ERD tool   Output: PDF/image + short report

*Your task*
- Do the ERD mapping. Using the Help Desk ERD on page 2, map it into a normalized relational
schema.

*Requirements*
- Map all 10 entities and every attribute, with data types.
- Identify PK, FK, UNIQUE and NULL/NOT NULL constraints.
- Translate every 1:1, 1:M and M:N relationship correctly, using junction tables where needed.
- Choose cascade or restrict rules for deletes.
- Draw the mapping diagram yourself, with a legend, your name, date and tool used.

*Business rules*
- Each ticket has at most one SLA record.
- Not every ticket concerns an asset.
- A closed ticket must have a closing date.
- A user cannot be added to the same team twice, or assigned to the same ticket twice.
- The technician and the person who assigns the ticket are both users.
- Requesters must not see internal comments.
- SLA timestamps and breach status are kept for reporting.

*Deliverables*
- Mapping diagram (PDF or high-resolution image).
- Short justification of junction tables, 1:1 rules, optional FKs and delete rules.
