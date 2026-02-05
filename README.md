# Where Is My Bus – Real-Time Bus Tracking System

## Overview
Where Is My Bus is a real-time, multi-application bus tracking system designed to solve the problem of unreliable and opaque public bus tracking.
The system is built using Flutter and Firebase, and is split into three independent applications — **Admin**, **Driver**, and **User** — each with a clearly defined responsibility.
The project demonstrates system-level thinking, real-time data handling, background services, permission-based visibility, and scalable architecture suitable for real-world deployment.

---

## Problem Statement
In many cities, commuters lack reliable visibility into:
- Where a bus currently is
- Whether it is active or inactive
- Which routes are currently operational

At the same time, transport operators need:
- Centralized control over drivers
- The ability to manage routes dynamically
- Fine-grained permission control over live location sharing

This project addresses both sides by separating concerns into three dedicated applications backed by a shared real-time data source.

---

## High-Level Architecture (Textual Overview)
- Firebase Cloud Firestore acts as the single source of truth
- Driver app writes live location data
- Admin app reads all data and controls permissions and routes
- User app reads filtered, permission-safe data only

---

## Applications Overview

### 1. Admin App
The Admin App is the **control plane** of the system.

**Responsibilities:**
- Secure admin login with OTP verification
- Live map view of all buses
- Create and manage drivers
- Create and assign routes
- Grant or revoke driver visibility for users
- Monitor inactive or disabled buses

**Key Behavior:**
- When a driver is revoked:
  - Admin still sees the driver’s live location
  - Users no longer see that bus
  - Driver is notified via UI to contact admin

---

### 2. Driver App
The Driver App is the **data producer**.

**Responsibilities:**
- Driver authentication
- Continuous GPS tracking
- Route visualization
- Background location sharing

**Key Behavior:**
- Uses Android foreground service with persistent notification
- Location updates continue even if the app is closed
- Location sharing respects admin permissions
- Displays assigned route using map polylines

---

### 3. User App
The User App is the **consumer-facing application**.

**Responsibilities:**
- User registration and login
- Search buses based on start and end points
- View live bus locations
- View complete bus routes on map

**Search Logic:**
A bus is shown only if:
- It covers both the user’s start and end points
- It has not already passed the user’s starting point
- It is allowed for public visibility by the admin

---

## System Data Flow

### Driver App
- Publishes live GPS coordinates to Firestore
- Updates route progress

### Admin App
- Reads all driver locations
- Controls `isAllowed` permission flags
- Manages route definitions

### User App
- Reads only drivers with `isAllowed = true`
- Filters buses based on route coverage logic
- Displays live data on Google Maps

---

## Location Sharing & Permissions Model
Each driver document contains a permission flag:
- `true` → visible to users  
- `false` → hidden from users, visible only to admin  

This allows:
- Immediate enforcement without stopping background tracking
- Safe operational control
- Clear separation between monitoring and public visibility

---

## Authentication & Security

### Admin
- Username + password
- OTP verification via Firebase Phone Auth

### Driver
- Username + password

### User
- Email/password signup and login

Sensitive configuration files and API keys are excluded from version control.

---

## Route Management Logic
- Routes are stored as a list of `LatLng` points in Firestore
- Polylines are rendered directly from stored coordinates
- Avoids reliance on paid routing APIs
- Supports future upgrade to Google Directions API if needed

---

## Technology Stack

**Frontend**
- Flutter (3 applications)
- BLoC state management
- Google Maps SDK

**Backend**
- Firebase Cloud Firestore
- Firebase Authentication
- Firebase Security Rules

**Platform**
- Android foreground services
- Background location tracking

---

## Repository Structure
This repository documents the **system design and architecture** only.

Application repositories:
- Admin App: https://github.com/denimsahu/admin
- Driver App: https://github.com/denimsahu/driver23
- User App: https://github.com/denimsahu/user

Each application has its own README with setup instructions.

---

## Setup & Prerequisites
To run any app locally:
- Flutter SDK installed
- Firebase project configured
- Google Maps API key added locally
- Required Firebase configuration files added (not committed)

Refer to individual app READMEs for details.

---

## Notes for Reviewers
This project was built to demonstrate:
- Real-time system design
- Clean separation of responsibilities
- Practical use of background services
- Permission-based data visibility
- Production-oriented Flutter architecture

The code prioritizes clarity, correctness, and scalability over shortcuts.
