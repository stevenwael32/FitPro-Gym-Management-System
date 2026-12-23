# FitPro – Gym Management System

FitPro is a gym management system concept designed to organize daily gym operations and provide members with a single place to manage their memberships, classes, workout plans, and progress. The project documentation includes a UML class diagram, use-case specifications, and UI screen designs for the member portal and gym administration dashboard.

## Project Overview

The system is designed around two main experiences:

- **Member Portal:** Members can view their subscription, use a digital check-in code, browse and book group classes, review workout and diet plans, track body measurements, and receive notifications.
- **Gym Administration:** Staff can manage members and attendance, membership plans, trainers and classes, payments and invoices, equipment maintenance, and operational reports.

## Main Features

| Feature | Description |
|---|---|
| Member Registration | Register new members, save their contact details, and generate a member ID. |
| Membership Plans & Subscriptions | Create and manage plans, subscribe members, and freeze eligible subscriptions. |
| Subscription Renewal | Renew an existing membership, update its end date, and issue a receipt. |
| Expiry Notifications | Identify subscriptions nearing expiration and notify members and front-desk staff. |
| Attendance Tracking | Check members in and out and review attendance records. |
| Trainer Management | Maintain trainer information, specialties, skills, and schedules. |
| Group Classes & Bookings | Schedule classes, display available spots, and manage member bookings and cancellations. |
| Workout & Diet Plans | Create and publish personalized exercise and meal plans. |
| Member Progress | Record and review weight and body measurements over time. |
| Payments & Invoices | Record full or partial payments, update invoice status, and provide receipts. |
| Equipment & Maintenance | Track machine status, report faults, and save maintenance and repair history. |
| Reports | Generate reports about membership, attendance, and financial activity. |

## User Roles

The documented use cases identify the following actors:

- Member
- Front-desk employee
- Administrator
- Trainer
- Accountant
- Maintenance technician

Access and responsibilities depend on the operation being performed. For example, members interact with subscriptions and class bookings, while administrators and staff handle operational and administrative tasks.

## UI Screens

The included FitPro UI presentation illustrates these screens:

1. **Member Login** – Sign in using a Member ID or email address.
2. **Member Dashboard** – Subscription status, digital check-in, upcoming class, weekly classes, workout and diet information, and progress summary.
3. **Admin Dashboard** – Key gym statistics, subscriptions nearing expiry, and recent activity.
4. **Members & Check-in** – Member lookup and attendance check-in interface.
5. **Invoices & Payments** – Invoice list, collection totals, outstanding balances, and payment methods.
6. **Equipment & Maintenance** – Equipment inventory, machine status, last inspection, and repair notes.

## UML Class Model

The supplied UML class diagram describes the main entities and their responsibilities, including:

- `User`, `Member`, `Employee`, and `Trainer`
- `Subscription` and `MembershipPlan`
- `AttendanceRecord` and `ProgressRecord`
- `WorkoutDietPlan` and `GroupClass`
- `Payment` and `Equipment`

The model captures core attributes and operations such as profile updates, subscription renewal and freezing, attendance check-in/check-out, progress logging, class booking, payment recording, and equipment repair tracking.

## Use-Case Documentation

The use-case document describes the system's main workflows, including normal flows, alternative flows, exceptions, actors, triggers, and preconditions. Examples include handling duplicate member contact details, freezing a subscription when freeze days are available, applying a discount during renewal, recording partial payments, and logging equipment repairs.

## Project Files

| File | Contents |
|---|---|
| `FitPro Gym Management System #U2013 UI Screens.pptx` | UI screen designs for the member portal and administration dashboard. |
| `gym_management_system.pdf` | UML class diagram. |
| `Template Use Case 8-12.docx` | Use-case specifications and project team information. |
| `WhatsApp Image 2026-12-21 at 2.28.23 PM.jpeg` | Supporting project image. |

## Team

The use-case document lists the following project team members:

- يوسف ايمن عبدالرحيم
- ابراهيم احمد محمد
- ابراهيم خالد قرنى
- حسن رجب حسن
- أحمد ياسر عبدالغني
- خالد عبد المنعم محمد
- حازم حجاج سيد
- أحمد زايد حسين حسين
- استيفن وائل يعقوب
- انس احمد لطفى

## Project Information

- **Application:** Gym Management System (FitPro)
- **Document version:** 2.0
- **Date recorded in the use-case document:** November 10, 2026

## Scope Note

The supplied project archive contains design screens and system-analysis documentation (UML and use cases). It does not include application source code or setup instructions; therefore, this README describes the documented design and scope rather than claiming that a runnable application is included.
