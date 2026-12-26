# sf30-talentbridge
## Learning log

- **Day 1 (20.12.2026):** Set the org time zone and created two sample Account records (fictional companies) to work with throughout the challenge.
  - **Bonus — storage:** Setup → Administration → Data → Storage Usage (or Quick Find: "Storage Usage").
    Developer Edition limits: Data Storage 5 MB, File Storage 20 MB. Currently used: 76 KB data (1%).
    Why a recruitment agency cares: every candidate, job and activity record uses data storage (most records count as ~2 KB each), and uploaded CVs use file storage. Volume grows fast, and when the limit is reached users can't create new records. Extra storage is a paid add-on, so the agency needs a plan for archiving or deleting old candidate data, which also lines up with GDPR retention rules.
- **Day 2 (26.12.2026):** Created the custom object Job Opening (Job_Opening__c) with fields Client (lookup to Account), Status (picklist: Open / On Hold / Closed) and Min Experience (number, years); added 3 job openings and an "Open Jobs" list view.
  - **Bonus:** A field's label is what users see on screen and can be renamed safely; its API name (e.g. Min_Experience__c) is what code, formulas and integrations use, so changing it can break them.
- **Day 3 (26.12.2026):** Built a many-to-many link between candidates and jobs: custom object Candidate (Candidate__c) with Email, Phone and Total Experience; junction object Application (Application__c, auto number APP-{0000}) with master-detail fields to Job Opening and Candidate and a Stage picklist (Applied to Rejected); roll-up summary Applicant Count on Job Opening; created candidates Priya Sharma (3 yrs), Arjun Reddy (1.5) and Sneha Rao (0) and their applications (Priya to Salesforce Developer, Arjun and Sneha to QA Engineer); QA Engineer's Applicant Count now shows 2.
  - **Bonus:** A Roll-Up Summary field on Account can't count Job Openings because Client__c is a lookup, not master-detail; roll-up summaries only work on the master side of a master-detail relationship.
