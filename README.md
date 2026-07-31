# RiverGuard AI

Build a Complete Full-Stack AI-Powered Illegal Sand Mining Detection System

Create a modern, production-quality full-stack web application called RiverGuard AI – Illegal Sand Mining Detection System.

Objective

Develop an intelligent monitoring platform for the AP Mines & Geology Department, GVMC, and Revenue Department to detect illegal sand mining in rivers near Visakhapatnam using Sentinel-2 satellite imagery, Google Earth Engine, GIS maps, and AI-based change detection.

The application should look like a real government dashboard with modern UI, responsive design, animations, authentication, and complete CRUD functionality.

Technology Stack

Frontend

React

TypeScript

Tailwind CSS

shadcn/ui

React Router

React Query

Recharts

Framer Motion

React Leaflet

Backend

Supabase Backend

PostgreSQL

Supabase Authentication

Supabase Storage

Edge Functions

Maps

Leaflet

OpenStreetMap

GeoJSON

Satellite

Google Earth Engine Integration (placeholder API)

Sentinel-2 Imagery

Charts

Recharts

Authentication

Email & Password

JWT

Role-based access

User Roles

Admin

Can manage everything.

Mines Officer

Can monitor rivers, verify incidents, assign teams.

Supervisor

Can approve reports and monitor officers.

Commissioner

Can view analytics and city-wide monitoring.

Login Page

Beautiful government-themed login page.

Include

Logo placeholder

Background animation

Email

Password

Remember Me

Forgot Password

Sign In

Government branding

Responsive layout

After login redirect to Dashboard.

Dashboard

Modern government dashboard.

Top Navbar

Notifications

User profile

Search

Dark mode

Settings

Sidebar

Dashboard

Live Detection

River Monitoring

Satellite Change Detection

Incidents

Drone Verification

Reports

Analytics

Users

Settings

Logout

Dashboard Cards

Total Rivers

Active Alerts

Illegal Mining Incidents

Verified Incidents

Drone Surveys

Monthly River Changes

Charts

Monthly Detection Trend

Incidents by River

Risk Level Distribution

Officer Performance

Alert Statistics

Activity Feed

Recent incidents with timestamps.

Rivers

Monitor

Gosthani River

Sarada River

Champavathi River

Each river card shows

River name

Monitoring status

Last satellite scan

Risk level

Number of alerts

Recent change percentage

Officer assigned

Live Detection Page

Interactive GIS map.

Features

OpenStreetMap

Leaflet

Ward boundaries

River boundaries

GeoJSON overlays

Satellite toggle

Layer control

Fullscreen

Zoom controls

Legend

Markers

Green

No mining

Yellow

Suspicious

Orange

Likely mining

Red

Confirmed illegal mining

Popup

Coordinates

Village

River

Confidence

Detected Area

Image

Timestamp

Buttons

Verify

Assign Officer

Ignore

Generate Report

Satellite Monitoring

Create interface for

Monthly Sentinel-2 comparison.

Display

Previous image

Current image

Difference image

NDWI layer

Change detection layer

Controls

Date picker

River selector

Threshold slider

Generate Detection

Download GeoJSON

Download Report

AI Detection

Create AI prediction interface.

Inputs

River imagery

Vegetation index

River width

Water index

Output

Risk %

Confidence %

Illegal Mining Score

Status

Normal

Moderate

High

Critical

Incident Management

Complete CRUD.

Incident fields

ID

River

Village

Coordinates

Date

Risk

Assigned Officer

Remarks

Evidence

Status

Pending

Verified

Resolved

Rejected

Buttons

Create

Edit

Delete

Assign

Resolve

Export

Search

Filter

Pagination

Drone Verification

Upload

Drone Images

Before image

After image

Inspector

Date

Location

AI Comparison

Generate verification report

Store images in Supabase Storage.

Reports

Generate professional reports.

Weekly

Monthly

Quarterly

Annual

Include

Maps

Charts

Statistics

Officer notes

Download PDF

Print

Analytics

Interactive charts.

River-wise analysis

Monthly trends

Ward-wise incidents

Heatmaps

Officer performance

Risk prediction

AI confidence trend

Notifications

Real-time notifications.

Alert types

Illegal mining detected

Officer assigned

Report generated

Satellite scan completed

Unread badge

Notification drawer

User Management

Admin only.

Create

Edit

Delete

Deactivate

Reset password

Assign roles

Settings

Detection threshold

Notification preferences

Dark mode

Language

River monitoring frequency

Database (Supabase)

Create normalized PostgreSQL tables.

users

profiles

rivers

river_boundaries

satellite_images

detections

alerts

incidents

drone_surveys

reports

notifications

settings

activity_logs

Include proper foreign keys and indexes.

Seed Data

Populate

3 rivers

20 officers

100 incidents

50 alerts

12 months of analytics

Sample drone surveys

Sample satellite scans

UI Design

Professional government dashboard.

Blue and green color palette.

Rounded cards

Soft shadows

Glassmorphism

Responsive

Smooth animations

Loading skeletons

Empty states

Success/error toasts

Modern typography

Professional icons

Features

Role-based access control

Advanced search

Filtering

Sorting

Pagination

CSV export

PDF export

GeoJSON support

Responsive design

Dark mode

Audit logs

Future Integrations (Placeholder)

Google Earth Engine

Sentinel-2 API

Drone API

SMS Gateway

Email Gateway

Weather API

Machine Learning Prediction API

Deliverables

Generate a complete Lovable project including:

Complete React frontend

Supabase backend

PostgreSQL schema

Authentication

Database migrations

Responsive pages

CRUD functionality

Leaflet GIS dashboard

Analytics

Reports

Role-based authentication

Modern UI

Seed data

Production-ready project structure

The application should be fully functional with Supabase and easy to deploy. Where external services (Google Earth Engine, Sentinel-2, SMS, ML APIs) are not available, create clean service abstractions and realistic mock data so the application remains fully demoable for a Smart India Hackathon presentation.        do complete prototype

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://earth-guard-alert.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/d63bac77-f44d-4129-9ca8-1d41a9fef0d3).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
