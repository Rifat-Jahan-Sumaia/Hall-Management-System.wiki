Contents to be added.

# Title and Team Details
***
## Project Title
***
### Hall Management System
 ![Short_Logo](assets/mir-mosharraf-hossain-hall.jpg)

## Team Details
***
* Rifat Jahan Sumaia (Roll: 356)
* Habiba Akter (Roll: 360)
* Ummatun Khatun (Roll: 355)
* Sharmin Jahan (Roll: 354)

Batch 50<br>
Department of Computer Science & Engineering<br>
Jahangirnagar University, Bangladesh

# Overview of the project

##HallMate – Integrated Hall Management and Allocation System

**The Hall Management System (HMS)**is a comprehensive software solution developed to efficiently manage student accommodations, hall-related activities, financial transactions, events, and various administrative operations within an educational or institutional setting.

The system is designed to serve multiple user groups—students, staff, and administrators—by providing role-specific functionalities tailored to their responsibilities and access levels. HMS ensures secure, transparent, and streamlined operations, promoting better resource management and improved user experience.

## Key Features

### 1. Room Allotment and Management

* Students can request room allotment and room changes.
* View assigned rooms and check availability of rooms with pricing details.
* Staff and Admin can manage room availability and pricing.

### 2. Assign Exam Committee
The exam committee can allocate courses to teachers based on their skills and availability. This ensures that the right teachers are assigned to the appropriate courses, improving course management efficiency.

### 3. Performance Tracking (Chairman)
Allows the chairman to evaluate the performance of teachers and courses, ensuring quality education is being delivered consistently across the department.

### 4. Course Assignment (Exam Committee)
Teachers are assigned to courses, and they receive automatic notifications. Real-time dashboard updates reflect their assigned responsibilities, keeping everyone informed.

### 5. Semester Progress Overview (Exam Committee)
Provides a summary of the progress of all courses, helping exam committees ensure that courses are advancing as planned.

### 6. Teacher's Dashboard
A personalized dashboard where teachers can access their schedules, events, and academic calendar, helping them stay organized and on top of their tasks.

### 7. Class and Tutorial Overview
Enables teachers to keep track of their classes and tutorials, ensuring alignment with the course objectives and planned lessons.

### 8. Kanban Workflow (Teacher)
A visual task management tool that helps teachers organize and track the progress of their activities through a Kanban board, streamlining task management.

### 9. AI Workflow Suggestions
AI-powered suggestions assist teachers in prioritizing and completing pending tasks more efficiently, helping them stay productive.

### 10. Performance Tracking (Teacher)
Teachers can visualize their performance using charts that compare their progress with expected goals, helping them identify areas for improvement.

### 11. Report Generation (Teacher)
Automatically generates detailed reports on teacher performance, with AI-driven insights and suggestions for improvement, simplifying report creation.

### 12. Messaging System
A communication tool that fosters collaboration between faculty members, exam committees, and administrators, enhancing teamwork and information sharing.

![Kanban Board](resources/images/kanban.jpg)
# Project Flow Screen and Flow
![Project Flow Teacher](resources/images/project_flow.png "Project Flow from Teacher's Perspective")


# User Interface

[[assets/UI.png]]
This is the Dashboard for the chairman of the department to see an overview of the all active semesters in the department.

# Hall/Hostel Management System – Functional Flows

## 1. Login
- **Trigger:** User enters email/ID and password.  
- **Flow:**
  - System verifies credentials against the database.  
  - If correct → user is redirected to **dashboard**.  
  - If wrong → error message shown.  
- **Rules Needed:** Authentication, session management, role-based access.  

## 2. Request Room Allotment
- **Trigger:** User clicks "Request Room".  
- **Flow:**
  - User selects hall and room preference (single/double, AC/non-AC, price range).  
  - System checks **availability**.  
  - Request stored as **pending approval** by admin/hall manager.  
  - User gets confirmation message/email.  
- **Rules Needed:** No double booking, prioritization rules.  

## 3. Request Room Change
- **Trigger:** User wants to change current room.  
- **Flow:**
  - User submits request with reason.  
  - System checks if another room is available.  
  - Admin approves/rejects.  
  - On approval → database updates with new room allocation.  
- **Rules Needed:** One active room per student, minimum stay before request.  

## 4. Purchase Coupon
- **Trigger:** User selects coupon type (meal/monthly/guest).  
- **Flow:**
  - User chooses quantity/dates.  
  - Price calculated.  
  - Payment gateway opens.  
  - After payment success → coupon ID generated.  
- **Rules Needed:** Coupon validity, refund/cancellation rules.  

## 5. Pay Hall Fee
- **Trigger:** User selects "Pay Fees".  
- **Flow:**
  - System retrieves due amount.  
  - User selects payment method.  
  - Transaction processed.  
  - Receipt generated.  
- **Rules Needed:** Penalty rules, finance system integration.  

## 6. Request Hall Transfer
- **Trigger:** User applies for transfer to another hall.  
- **Flow:**
  - User selects target hall.  
  - Admin checks vacancy.  
  - If approved → old hall cleared, new hall assigned.  
- **Rules Needed:** Allowed only within semester boundaries, dues cleared first.  

## 7. View Due Fees
- **Trigger:** User clicks "View Dues".  
- **Flow:**
  - System fetches outstanding fees.  
  - User sees breakdown.  
  - Option to pay immediately.  
- **Rules Needed:** Distinguish between mandatory and optional fees.  

## 8. Report Problem
- **Trigger:** User submits problem report.  
- **Flow:**
  - Problem logged with category/priority.  
  - Ticket generated.  
  - Notification sent to maintenance staff.  
  - Status updated until resolved.  
- **Rules Needed:** Escalation mechanism for delays.  

## 9. Participate in Events
- **Trigger:** Student clicks "Participate".  
- **Flow:**
  - System checks registration window and eligibility.  
  - User confirms participation.  
  - Entry added to event list.  
- **Rules Needed:** Seat limits, fees if applicable.  

## 10. Submit Hall Clearance
- **Trigger:** At the end of semester/stay.  
- **Flow:**
  - Student requests clearance.  
  - System checks dues.  
  - Room condition inspected.  
  - Clearance certificate issued.  
- **Rules Needed:** All dues cleared, no pending complaints.  

## 11. See Available Rooms
- **Trigger:** User checks "Available Rooms".  
- **Flow:**
  - System displays hall-wise vacancy.  
  - Option to request allotment.  
- **Rules Needed:** Real-time availability update.  

## 12. View Availability & Price
- **Trigger:** User clicks "Room Pricing".  
- **Flow:**
  - System shows room types with pricing breakdown.  
  - Comparison option.  
- **Rules Needed:** Different rates for categories.  

## 13. Event Registration
- **Trigger:** Student registers for events.  
- **Flow:**
  - Event list displayed.  
  - User clicks "Register".  
  - If payment required → redirect to payment.  
  - Registration confirmation issued.  
- **Rules Needed:** Age/year restrictions, max participants.  

---

### Extra Elements
- **Rules:** Eligibility, priority, approvals.  
- **Images/UI:** Room maps, hall photos, receipts, event banners.  
- **Sounds/Alerts:** Payment confirmation, error messages, notifications.  

# Assets

* Logo of the Application
[[assets/logo.png]]
* Background image for kanban board
