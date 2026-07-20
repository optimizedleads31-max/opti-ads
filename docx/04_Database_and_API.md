# 04_Database_and_API.md

1. Database Philosophy

2. Database Standards

3. Multi Tenant Design

4. Organization Structure

5. User Model

6. Role System

7. Workspace Model

8. Subscription Model

9. Authentication Tables

10. Meta Integration

11. Ad Accounts

12. Campaign Tables

13. Ad Set Tables

14. Ads Tables

15. Creative Library

16. Audience Tables

17. Daily Metrics

18. Hourly Metrics

19. Indicator Engine Tables

20. Formula Engine Tables

21. Health Score Tables

22. Prediction Tables

23. Alert Tables

24. Recommendation Tables

25. AI Ready Tables

26. Activity Logs

27. Notifications

28. Reports

29. Dashboard Layouts

30. User Preferences

31. Billing

32. Audit Logs

33. API Standards

34. REST API

35. API Versioning

36. Error Handling

37. Pagination

38. Filtering

39. Search

40. Rate Limiting

41. Webhooks

42. Future APIs

43. Migration Strategy

44. Index Strategy

45. Backup Strategy
1 Database Philosophy

Never build the database around pages.

Build it around the business.

Example

❌ Wrong

Dashboard Table
Campaign Page Table

Correct

Organizations

Users

Campaigns

Ads

Indicators

Alerts

Recommendations

Predictions

Health Scores

Pages only read data.

Database never knows UI exists.

2 Database Rules

Write rules like

Every table has UUID.

Every table has created_at.

Every table has updated_at.

Soft delete supported.

Audit logging enabled.

Version tracking.

Foreign key constraints.

Indexes documented.

No duplicated business data.

No calculated values permanently stored unless cached.

Every metric traceable to source.
3 Multi Tenant

This is enterprise SaaS.

Every record belongs to

Organization

↓

Workspace

↓

Ad Account

↓

Campaign

↓

AdSet

↓

Ad

↓

Metrics

Never mix data.

4 Organization Structure
Organization

↓

Workspaces

↓

Members

↓

Roles

↓

Permissions

↓

Projects (future)

↓

Integrations
5 User Table

Don't just write columns.

Document everything.

UUID

Email

Password

2FA

Timezone

Language

Avatar

Status

Preferences

Last Login

Created

Updated

Deleted

Also define

Indexes

Relationships

Validation

Security

6 Meta Integration

Everything Meta should be normalized.

Meta Account

↓

Business Manager

↓

Ad Account

↓

Campaign

↓

Ad Set

↓

Ad

↓

Creative

↓

Insights

↓

Conversions

Never store duplicated IDs.

7 Campaign Tables

Not only

Campaign Name

Budget

Status

Instead

Campaign Health

Campaign Momentum

Campaign Risk

Campaign Confidence

Campaign Score

Campaign Tags

Campaign Labels

Campaign Objective

Campaign Learning Phase

Campaign Lifecycle

Campaign Sync Status

Campaign Currency

Campaign Attribution

Campaign Timezone

Campaign Owner

Campaign Source

Campaign Archive

8 Creative Library

Huge module.

Creative

↓

Versions

↓

Images

↓

Videos

↓

Thumbnails

↓

Performance

↓

Creative Health

↓

Creative Fatigue

↓

Creative DNA

↓

Creative Similarity

↓

Creative Lifecycle

↓

Creative Notes

Future

AI Summary

OCR

Emotion Score

Hook Score

9 Metrics

Don't mix metrics.

Separate

Daily

Hourly

Realtime

Historical

Aggregated
10 Indicator Tables

Dynamic.

Never hardcode indicators.

Indicator Definition

↓

Formula

↓

Configuration

↓

Dependencies

↓

Calculation Schedule

↓

Thresholds

↓

Output

↓

Version

↓

Status

Unlimited indicators.

11 Formula Engine

Separate.

Formula

↓

Variables

↓

Conditions

↓

Dependencies

↓

Output

↓

Validation

↓

Version

↓

History
12 Health Score

One of biggest USPs.

Store

Campaign Health

Creative Health

Audience Health

Account Health

Organization Health

Everything.

13 Prediction Tables

Store

Prediction

Confidence

Forecast

Evidence

Time Window

Algorithm

Accuracy

Version

History

14 Recommendation Tables

Never

Recommendation Text

Only.

Need

Reason

Confidence

Priority

Expected Impact

Risk

Evidence

Related Indicators

Status

Accepted

Rejected

Executed
15 API Philosophy

The API must be

Predictable

RESTful

Versioned

Secure

Typed

Documented

Fast

Consistent

16 API Naming

Never

/getCampaign

/getData


Instead

GET

/api/v1/campaigns

POST

/api/v1/campaigns

PATCH

/api/v1/campaigns/{id}

DELETE

/api/v1/campaigns/{id}
17 Standard API Response

Everything follows

{
  "success": true,
  "data": {},
  "meta": {},
  "pagination": {},
  "errors": []
}

Never random.

18 Error Format

Always

{
  "success": false,
  "code": "CAMPAIGN_NOT_FOUND",
  "message": "Campaign not found.",
  "details": {},
  "trace_id": ""
}
19 Pagination

Cursor Based.

Not Offset.

Supports

Next

Previous

Sorting

Filtering

Search

20 Filters

Every endpoint

Supports

Date

Status

Objective

Country

Platform

Health

Score

Owner

Tags

Search

21 Search

Global Search.

Search everything.

Campaigns

Ads

Creatives

Indicators

Alerts

Reports

Organizations

Users

22 Webhooks

Future.

Every event

Campaign Updated

Budget Changed

Creative Uploaded

Alert Triggered

Recommendation Generated

Prediction Updated

23 Future API

Google Ads

TikTok

LinkedIn

Shopify

HubSpot

Slack

WhatsApp

Email

OpenAI

Claude

Gemini

Everything should plug into adapters.
