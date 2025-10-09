# SmartCourier Management System (Pega)

**Platform:** Pega 24.2 (Constellation)

[Download Project Zip](https://drive.google.com/file/d/1tmuJCLYc7lBJO7udIt5PjX2E6ARYqmJ_/view?usp=sharing)  <!-- Top link for visibility -->
## Project Overview

The **SmartCourier Management System** is a courier distribution application developed on Pega Constellation 24.2. It handles the end-to-end lifecycle of courier requests, from user registration to final delivery, with automated approvals, notifications, and role-based workflows.

The system enables customers to book courier services online while ensuring efficient management for administrators, managers, and delivery staff.

## Features Implemented

1. **User Portal & Authentication**

   * Users can **Register** or **Login** via the portal.
   * Registration details are stored in **Data Pages**, and login credentials are verified against the stored data.

2. **Terms & Conditions**

   * Users must accept **Terms & Conditions** before proceeding with booking.

3. **Sender & Receiver Details**

   * Users provide sender and receiver information, including addresses and contact details.

4. **Order Placement & Validation**

   * Users add courier orders specifying weight, type (Confidential/Fragile), and delivery service (Domestic/International).
   * Orders exceeding **1 kg** trigger a **manager approval workflow**.

5. **Manager & Payment Approval**

   * Managers approve or reject orders exceeding 1 kg.
   * If approved, the order proceeds to **payment**, with both user and manager approval workflows for confirmation.

6. **Pickup & Delivery Workflow**

   * **Pickup Agent** confirms collection of the item.
   * **Delivery Agent** manages transit and delivery.
   * Status updates are sent automatically at every stage (Picked Up → In Transit → Delivered).

7. **Automated Notifications**

   * Emails are triggered for:

     * Case rejection
     * Case cancellation
     * Feedback submission
     * Successful delivery

8. **Optional Actions**

   * Users can submit **feedback** or **cancel a case** before pickup.

9. **Case Lifecycle Management**

   * Status tracking: Open → In Progress → Resolved-Completed / Resolved-Rejected / Resolved-Withdrawn / Resolved-Returned.
   * System enforces restrictions on certain items (e.g., Aerosols, Dairy, Fresh Food, Cash).

## Roles Implemented

* **Customer** – Book orders, make payments, provide feedback.
* **Manager** – Approve/reject orders >1 kg, approve payments.
* **Pickup Agent** – Confirm pickup of parcels.
* **Delivery Agent** – Update delivery status and confirm completion.
* **Admin** – Oversee cases, manage re-routing, approve or reject based on rules.

## Key Concepts Covered

* Case Management
* Data Pages & Data Modeling
* Decision Tables & Logic Design
* Correspondence (Email Notifications)
* Role-Based UI and SLA Management
* Optional Actions & Dynamic Case Handling
* Testing and Delegation

## Workflow Summary

```
Register/Login → Accept Terms → Enter Sender & Receiver Details → Add Order 
    → [Order >1kg?] → Manager Approval → Payment → Pickup → Delivery → Feedback & Completion
```

* Any rejection triggers an email to the user with the reason.
* Status updates are automated for each step.

---
## Download Project

You can download the **SmartCourier Management System (Pega)** project zip file from [Google Drive here](https://drive.google.com/file/d/1tmuJCLYc7lBJO7udIt5PjX2E6ARYqmJ_/view?usp=sharing).  <!-- Bottom detailed section -->
