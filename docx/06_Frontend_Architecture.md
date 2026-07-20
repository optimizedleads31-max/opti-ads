# 06_Frontend_Architecture.md

---

# Table of Contents

1. Frontend Philosophy

2. Technology Stack

3. Application Architecture

4. Monorepo Structure

5. Folder Structure

6. Feature Based Architecture

7. Routing

8. Layout System

9. State Management

10. Server State

11. Authentication

12. Authorization

13. API Layer

14. Component Architecture

15. Design Tokens

16. Theme System

17. Forms

18. Tables

19. Charts

20. Dashboard Widgets

21. Search System

22. Filters

23. Notifications

24. Error Handling

25. Loading States

26. Empty States

27. Responsive Design

28. Accessibility

29. Performance Optimization

30. Security

31. Internationalization

32. Offline Support

33. Testing

34. Coding Standards

35. Future Expansion

---

# 1. Frontend Philosophy

The frontend of Meta Intelligence OS is not a collection of screens.

It is an interactive intelligence workspace designed for performance marketers, agencies, analysts, and enterprise organizations.

Every interface should prioritize decision-making over data presentation.

The frontend must:

- Be fast
- Be modular
- Be scalable
- Be accessible
- Be responsive
- Be reusable
- Be maintainable

Business logic must never exist inside UI components.

Components display information.

Services retrieve information.

Hooks manage interaction.

The backend remains the source of business intelligence.

---

# 2. Technology Stack

Framework

React 19+

Language

TypeScript

Build Tool

Vite

Package Manager

pnpm

Routing

React Router

Server State

TanStack Query

Global State

Redux Toolkit

Forms

React Hook Form

Validation

Zod

Styling

Tailwind CSS

Animation

Framer Motion

Charts

Apache ECharts

Tables

AG Grid Enterprise

Icons

Lucide React

Date

Day.js

Utilities

clsx

Testing

Vitest

React Testing Library

Playwright

---

# 3. Application Architecture

The frontend follows Feature Based Architecture.

Every feature is isolated.

Every feature owns:

Components

Pages

Hooks

Services

Types

Constants

Utilities

Tests

No feature directly depends on another feature.

Shared functionality exists inside shared packages.

---

# 4. Monorepo Structure

apps/

web/

admin/

mobile/

packages/

ui/

hooks/

utils/

types/

theme/

api/

config/

assets/

docs/

---

# 5. Folder Structure

web/

src/

app/

pages/

features/

components/

layouts/

hooks/

contexts/

providers/

services/

api/

store/

theme/

constants/

types/

utils/

assets/

styles/

tests/

---

# 6. Feature Architecture

Every feature follows identical structure.

Example

features/

campaigns/

pages/

components/

hooks/

api/

services/

types/

constants/

utils/

tests/

Never place unrelated files inside another feature.

---

# 7. Routing

Route Groups

Authentication

Dashboard

Campaigns

Ad Sets

Ads

Creatives

Audience

Indicators

Predictions

Alerts

Reports

Admin

Settings

Help

Use Lazy Loading.

Code Splitting.

Nested Routing.

Protected Routes.

---

# 8. Layout System

Desktop

Sidebar

Top Navigation

Content

Inspector Panel

Tablet

Responsive Sidebar

Adaptive Navigation

Mobile

Bottom Navigation

Drawer Navigation

Adaptive Cards

Never horizontal scrolling.

---

# 9. State Management

Redux stores only global UI state.

Examples

Theme

Sidebar

User

Workspace

Filters

Preferences

Notification Center

Server data never stored in Redux.

---

# 10. Server State

Use TanStack Query.

Caching

Prefetching

Optimistic Updates

Background Refetch

Infinite Queries

Pagination

Mutations

Retries

Offline Cache

---

# 11. Authentication

JWT

Refresh Token

Auto Refresh

Protected Routes

Session Expiry

Remember Device

Secure Storage

---

# 12. Authorization

Role Based Rendering.

Permission Based Navigation.

Feature Flags.

Hidden Routes.

Dynamic Menus.

---

# 13. API Layer

Every request passes through API Client.

Axios

Request Interceptors

Response Interceptors

Retry Logic

Error Mapping

Refresh Token

Cancellation

Timeout

Logging

---

# 14. Component Architecture

Three Levels

Primitive Components

Composite Components

Feature Components

No duplicated components.

Everything reusable.

---

# 15. Design Tokens

Colors

Spacing

Typography

Radius

Elevation

Animation

Breakpoints

Opacity

Z-index

Transitions

Managed centrally.

---

# 16. Theme System

Light Theme

Dark Theme (future ready)

Brand Theme

Enterprise Theme

Dynamic Accent Color

CSS Variables

---

# 17. Forms

React Hook Form

Zod

Inline Validation

Auto Save

Dirty Tracking

Reset

Undo

Keyboard Friendly

---

# 18. Tables

AG Grid

Virtualization

Sorting

Filtering

Grouping

Pinning

Export

Saved Views

Resizable Columns

Keyboard Navigation

Sticky Headers

---

# 19. Charts

Apache ECharts

Responsive

Animated

Interactive

Zoom

Export

Theme Aware

Lazy Loaded

Supported

Line

Bar

Area

Pie

Donut

Treemap

Heatmap

Radar

Timeline

Waterfall

Scatter

Gauge

---

# 20. Dashboard Widgets

Reusable Widget Framework.

Every widget contains

Header

Content

Footer

Loading

Error

Empty

Refresh

Settings

Resize

Collapse

Permission Check

Widgets configurable by users.

---

# 21. Search System

Global Search

Command Palette

Keyboard Shortcut

Autocomplete

Recent Searches

Pinned Results

Search Everything

Campaigns

Ads

Indicators

Reports

Users

Alerts

Settings

---

# 22. Filters

Universal Filter Engine.

Date

Campaign

Objective

Country

Platform

Health

Status

Tags

Owner

Workspace

Saved Filters

Share Filters

---

# 23. Notifications

Toast

Center

Realtime Feed

Unread Counter

Grouping

Priority

Dismiss

Archive

Action Buttons

---

# 24. Error Handling

Global Error Boundary

API Errors

Permission Errors

404

500

Offline

Retry

Fallback UI

---

# 25. Loading States

Skeleton

Spinner

Progress

Optimistic UI

Streaming Data

Lazy Components

---

# 26. Empty States

Illustration

Description

Suggested Action

Primary CTA

Secondary CTA

---

# 27. Responsive Design

Desktop

Large Laptop

Laptop

Tablet

Large Mobile

Small Mobile

Adaptive Layout

No horizontal scrolling

Touch Friendly

---

# 28. Accessibility

WCAG AA

Keyboard Navigation

Focus Management

ARIA Labels

Reduced Motion

Screen Reader Support

High Contrast

---

# 29. Performance Optimization

Lazy Loading

Dynamic Imports

Tree Shaking

Memoization

Window Virtualization

Suspense

Bundle Splitting

Image Optimization

Prefetch

Preload

60 FPS Target

---

# 30. Security

Sanitize HTML

Prevent XSS

Secure Tokens

Content Security Policy

Trusted Types Ready

Secure Cookies

Permission Checks

No Sensitive Data in Client

---

# 31. Internationalization

English Default

RTL Ready

Translation Keys

Plural Rules

Timezone Aware

Number Formatting

Currency Formatting

---

# 32. Offline Support

Cache Last Data

Offline Banner

Reconnect Detection

Queue Pending Requests

Auto Sync

---

# 33. Testing

Unit Tests

Component Tests

Integration Tests

Visual Regression

Accessibility Tests

End-to-End Tests

Target Coverage

90%+

---

# 34. Coding Standards

Strict TypeScript

ESLint

Prettier

Absolute Imports

No Any Type

Small Components

Reusable Hooks

Single Responsibility

Composition Over Inheritance

No Hardcoded Values

Typed Props

Named Exports

Consistent File Naming

---

# 35. Future Expansion

The frontend architecture must support future expansion without major restructuring.

Future modules include:

Google Ads

TikTok Ads

LinkedIn Ads

AI Assistant

Marketplace

White Label

Plugin System

Custom Dashboards

Custom Widgets

Advanced Analytics

Native Desktop Application

The architecture must remain modular, extensible, and maintainable as the platform evolves into a complete Marketing Intelligence Operating System.