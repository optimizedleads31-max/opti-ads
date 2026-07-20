# 05_Backend_Architecture.md

1. Backend Philosophy

2. Technology Stack

3. Clean Architecture

4. Project Folder Structure

5. Dependency Injection

6. API Layer

7. Service Layer

8. Domain Layer

9. Repository Layer

10. Infrastructure Layer

11. Shared Core

12. Configuration Management

13. Authentication

14. Authorization

15. Middleware

16. Exception Handling

17. Logging

18. Validation

19. Background Workers

20. Scheduler

21. Cache Layer

22. Database Layer

23. File Storage

24. Event System

25. Notification Service

26. Indicator Engine

27. Formula Engine

28. Prediction Engine

29. Recommendation Engine

30. Alert Engine

31. Integration Layer

32. Meta API Service

33. External API Adapter Pattern

34. Testing Strategy

35. Security

36. Performance

37. Monitoring

38. CI/CD

39. Coding Standards

40. Future Expansion
Chapter 1
Backend Philosophy

The backend is not a CRUD application.

It is an Intelligence Engine.

Example

The backend of Meta Intelligence OS is responsible for transforming raw advertising data into meaningful business intelligence.

Its responsibilities extend beyond data persistence.

The backend performs:

• Data synchronization
• Mathematical calculations
• Indicator generation
• Statistical forecasting
• Recommendation generation
• Alert detection
• Health scoring
• Permission management
• Background processing
• API delivery

Business logic must never exist inside controllers.

Controllers only receive requests and return responses.

All intelligence belongs inside dedicated services.
Chapter 2
Tech Stack

Be explicit.

Language

Python 3.13+

Framework

FastAPI

ORM

SQLAlchemy 2.x

Validation

Pydantic v2

Migrations

Alembic

Queue

Celery

Cache

Redis

Scheduler

APScheduler

Time Series

TimescaleDB

Data Processing

Pandas

Polars

NumPy

Prediction

Scikit-learn

Statsmodels

Prophet

(XGBoost later)

Storage

MinIO

AWS S3 Compatible

Documentation

OpenAPI

Swagger

Redoc

Chapter 3
Clean Architecture

Never mix layers.

API

↓

Application

↓

Domain

↓

Repository

↓

Infrastructure

Rules

Controllers never talk to database.

Repositories never contain business logic.

Services never know SQL.

Domain never depends on FastAPI.

Infrastructure never changes business rules.

Chapter 4
Folder Structure
backend/

app/

core/

config/

constants/

exceptions/

middleware/

logging/

security/

utils/

api/

v1/

auth/

campaigns/

ads/

adsets/

creatives/

dashboard/

alerts/

recommendations/

predictions/

indicators/

formula/

reports/

services/

repositories/

domain/

schemas/

models/

workers/

tasks/

scheduler/

events/

notifications/

integrations/

meta/

future/

google/

tiktok/

linkedin/

tests/

scripts/

migrations/

docker/

Every folder documented.

Nothing ambiguous.

Chapter 5
Dependency Injection

Everything injectable.

Never instantiate services manually.

Bad

service = CampaignService()

Good

FastAPI Dependency Injection.

Repository Injection.

Configuration Injection.

Cache Injection.

Logger Injection.

Chapter 6
API Layer

Responsibilities

Receive Request

Validate

Authenticate

Call Service

Return Response

Nothing else.

Chapter 7
Service Layer

This is the brain.

CampaignService

AdService

IndicatorService

PredictionService

RecommendationService

AlertService

FormulaService

HealthService

ReportService

NotificationService

SyncService

Chapter 8
Domain Layer

Contains

Business Rules

Entities

Value Objects

Policies

No FastAPI imports.

No SQL.

No HTTP.

Pure Python.

Chapter 9
Repository Layer

Only data.

CRUD

Transactions

Queries

Bulk Operations

Pagination

Search

Filtering

No business rules.

Chapter 10
Infrastructure

Everything external.

Redis

Meta API

Storage

SMTP

Webhooks

Slack

Future

Google Ads

TikTok

Everything isolated.

Chapter 11
Configuration

Environment Based.

Development

Testing

Production

Never hardcode.

Chapter 12
Authentication

JWT

Refresh Token

Rotation

Session Tracking

Device Tracking

Remember Me

2FA Ready

Social Login Ready

Password Reset

Email Verification

Chapter 13
Authorization

RBAC

Permissions

Organization

Workspace

Account

Campaign

Feature

API

Everything permission based.

Chapter 14
Middleware

Authentication

Authorization

Logging

Rate Limiting

Request ID

Tracing

Compression

Localization

Maintenance Mode

Everything modular.

Chapter 15
Exception Handling

Never return raw exceptions.

Central handler.

Error Codes.

Trace IDs.

Structured logging.

Chapter 16
Logging

Every action logged.

Authentication

Meta Sync

API Calls

Errors

Warnings

Predictions

Recommendations

Background Jobs

Everything searchable.

Chapter 17
Validation

Server Side.

Request.

Business.

Database.

Never trust frontend.

Chapter 18
Background Workers

Everything heavy.

Meta Sync

Indicator Calculation

Predictions

Alerts

Reports

Emails

Notifications

File Processing

No blocking requests.

Chapter 19
Scheduler

Every job configurable.

Intervals

Cron

Retry

Priority

Dependencies

Health Monitoring

Chapter 20
Cache

Redis.

Dashboard.

Indicators.

Permissions.

Configuration.

Session.

Prediction.

Alert counts.

Invalidate correctly.

Chapter 21
Event Driven Architecture

Everything emits events.

Campaign Updated

Creative Uploaded

Indicator Generated

Prediction Created

Alert Triggered

Recommendation Generated

Events decouple services.

Chapter 22
Integration Layer

Every external service follows Adapter Pattern.

MetaAdapter

GoogleAdapter

TikTokAdapter

ClaudeAdapter

OpenAIAdapter

Never directly call providers.

Chapter 23
Indicator Engine

Dedicated micro-module.

Dynamic registration.

Dependency graph.

Versioning.

Caching.

Parallel execution.

Health monitoring.

Unlimited indicators.

Chapter 24
Formula Engine

Independent of indicators.

Supports:

Variables

Conditions

Operators

Expressions

Dependency resolution

Future visual builder

Validation

Simulation mode

Chapter 25
Prediction Engine

No AI dependency.

Math-first.

Moving averages

Regression

Seasonality

Trend detection

Forecast confidence

Backtesting support

Chapter 26
Recommendation Engine

Outputs:

Recommendation

Reason

Confidence

Impact

Priority

Evidence

Estimated Benefit

Risk

User action tracking

Chapter 27
Alert Engine

Critical

High

Medium

Low

Opportunity

Deduplication

Escalation

Acknowledgement

Resolution tracking

Chapter 28
Security

JWT

HTTPS

CSRF

CORS

Rate Limiting

Encryption at Rest

Encryption in Transit

Secrets Manager

Input Sanitization

SQL Injection Prevention

XSS Protection

Audit Logs

Chapter 29
Testing

Unit Tests

Integration Tests

Contract Tests

Performance Tests

Load Tests

Background Worker Tests

Coverage Target

90%+

Chapter 30
Coding Standards

Every developer must follow:

SOLID
DRY
KISS
Repository Pattern
Service Layer Pattern
Typed Python
Pydantic validation
Black formatting
Ruff linting
Comprehensive docstrings
No hardcoded values
Modular architecture
Small focused services
🚀 Biggest Improvement

This is where I would make your platform significantly stronger than most competitors.

Instead of organizing backend code by pages or features, organize it around Business Capabilities.

For example:

Campaign Intelligence

├── Sync
├── Health
├── Indicators
├── Predictions
├── Recommendations
├── Alerts
├── Reports
└── Timeline

Instead of:

campaign_controller.py
campaign_service.py
campaign_model.py

Every major business capability becomes a self-contained module with its own API, services, repositories, tests, events, and background jobs.

This "vertical slice" architecture scales much better as the product grows and makes it easier to add new intelligence modules (like Google Ads or TikTok) without touching unrelated code.