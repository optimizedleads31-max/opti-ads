# 03_UI_UX_Design_System.md

---

# Meta Intelligence OS

UI / UX Design System

Version: 1.0

Status: Master Design Specification

---

# Purpose

This document defines every visual, interaction, usability, accessibility, layout, animation, and component rule for the Meta Intelligence OS platform.

Every screen, widget, dashboard, modal, table, chart, notification, and interaction must follow this specification.

No UI should be designed independently of this document.

The objective is to create one of the most polished enterprise SaaS experiences in the industry.

The product should feel closer to:

• Apple
• Linear
• Notion
• Stripe
• Vercel

rather than traditional enterprise dashboards.

---

# Design Philosophy

The interface should never feel overwhelming.

Advertising platforms naturally contain massive amounts of information.

The responsibility of the interface is not to display more information.

The responsibility is to display the right information at the right time.

Every pixel must reduce cognitive load.

Every interaction must increase confidence.

Every screen must communicate hierarchy immediately.

---

# Core UX Principles

## 1. Intelligence First

Users should never search for problems.

Problems should surface automatically.

---

## 2. Progressive Disclosure

Only show what is necessary.

Advanced information appears only when needed.

---

## 3. Decision Oriented

Every page must answer

What happened?

Why?

What should I do?

---

## 4. Speed

Every action should feel instant.

Target interaction latency:

<100ms

---

## 5. Consistency

Every page

Every button

Every table

Every chart

Every modal

must behave consistently.

---

# Visual Style

The uploaded reference image is the primary design language.

The interface must preserve its modern SaaS appearance while improving depth, consistency, accessibility, and responsiveness.

Characteristics:

• Bright workspace
• White cards
• Soft shadows
• Rounded corners
• Blue accent
• Minimal borders
• Professional spacing
• Large typography hierarchy
• Calm color palette
• Premium appearance

---

# Color System

Primary

Blue

Secondary

Slate

Success

Green

Warning

Amber

Danger

Red

Info

Sky

Neutral

Gray Scale

Background

#F8FAFC

Card

#FFFFFF

Border

#E5E7EB

Text Primary

#111827

Text Secondary

#6B7280

Muted

#9CA3AF

---

# Typography

Primary Font

Plus Jakarta Sans

Fallback

Inter

Weights

400

500

600

700

800

Heading Scale

H1

36px

H2

30px

H3

24px

H4

20px

H5

18px

Body

16px

Small

14px

Caption

12px

---

# Layout System

Desktop

1440+

Laptop

1280

Tablet

768

Mobile

390

Maximum Content Width

1600px

Grid

12 Columns

Spacing Scale

4

8

12

16

20

24

32

40

48

64

---

# Border Radius

Buttons

12px

Cards

20px

Modals

24px

Charts

20px

Inputs

12px

Dropdowns

14px

Tables

18px

---

# Shadows

Use only soft shadows.

Never use heavy dark shadows.

Cards should appear elevated without looking floating.

---

# Motion System

Animation Duration

100ms

150ms

250ms

350ms

Use Framer Motion.

Rules:

Fade

Slide

Scale

Layout Animation

Shared Element Transition

Never use distracting animations.

Motion should communicate state changes.

---

# Navigation

Left Sidebar

Collapsible

Search

Pinned

Favorites

Recently Viewed

Quick Access

Command Palette

---

# Top Navigation

Global Search

Notifications

Workspace Switcher

Organization Switcher

Profile

Theme

Settings

---

# Dashboard Rules

Every dashboard contains

Header

Health Summary

KPI Cards

Charts

Recommendations

Alerts

Recent Activity

Insights

Actions

---

# Card Design

Every card contains

Title

Subtitle

Status

Actions

Content

Footer

Cards must be reusable.

---

# Tables

Requirements

Virtualized

Column Resize

Column Pinning

Sorting

Filtering

Grouping

Export

Pagination

Saved Views

---

# Charts

Use ECharts.

Supported

Line

Bar

Area

Donut

Treemap

Heatmap

Scatter

Radar

Funnel

Waterfall

Timeline

All charts

Responsive

Animated

Interactive

Zoomable

Exportable

---

# Forms

Validation

Inline Errors

Autosave where appropriate

Keyboard Friendly

Accessible

---

# Buttons

Primary

Secondary

Ghost

Outline

Danger

Icon

Loading

Disabled

Every state documented.

---

# Inputs

Text

Email

Password

Number

Search

Select

Autocomplete

Date

Range

Tag

Multi Select

File Upload

Rich Text

---

# Notifications

Toast

Banner

Modal

Center

Realtime Feed

---

# Alert Severity

Critical

High

Medium

Low

Opportunity

Information

---

# Empty States

Every module must have

Illustration

Explanation

Suggested Action

CTA

---

# Loading States

Skeletons

Progress Bars

Optimistic Updates

---

# Error States

Clear explanation

Retry

Technical Details (expandable)

Support Link

---

# Accessibility

WCAG AA

Keyboard Navigation

Focus States

Screen Reader Labels

High Contrast Support

Reduced Motion

---

# Responsive Rules

Desktop First

Tablet

Mobile

No horizontal scrolling.

---

# Performance Goals

First Paint

<1 second

Interactive

<2 seconds

Animations

60 FPS

---

# Component Library

Build reusable components only.

Examples:

Button

Card

Modal

Drawer

Tabs

Accordion

Tooltip

Dropdown

Avatar

Badge

Timeline

Stat Card

Metric Card

Indicator Card

Health Card

Recommendation Card

Alert Card

Chart Wrapper

Data Table

Loading Skeleton

Empty State

Notification Panel

Command Palette

Sidebar

Topbar

Breadcrumb

Search

Pagination

Filter Panel

Date Picker

All components must be documented with props, states, accessibility behavior, and usage examples.

---

# Dashboard Identity

The application must not resemble a reporting tool.

It must resemble an operating system for marketing intelligence.

Every page should guide users toward decisions instead of simply presenting data.

Every interaction should increase clarity.

Every visualization should reduce analysis time.

Every recommendation should increase user confidence.

The interface should communicate precision, trust, speed, and intelligence.

The final product should feel like enterprise software built for professionals rather than a conventional analytics dashboard.

This document is the visual contract for the entire Meta Intelligence OS platform.