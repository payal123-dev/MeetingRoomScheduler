# 📅 Meeting Room Scheduler
---

## 📌 Overview

The **Meeting Room Scheduler** is a backend system designed to efficiently manage booking of meeting rooms within an organization. It ensures optimal utilization of rooms while preventing scheduling conflicts.

This project demonstrates strong **Low-Level Design (LLD)** skills, **object-oriented design**, and **time-slot management logic**.

---

## 🚀 Features

* 🏢 Multiple meeting rooms support
* 📅 Book meetings with time slots
* 🚫 Conflict detection (no overlapping bookings)
* 🔍 View available rooms for a given time
* ❌ Cancel or update bookings
* 📧 Email notifications for bookings
* 📄 Booking history tracking

---

## 🧠 Design Highlights

* Layered Architecture (**Controller → Service → Model**)
* Separation of Concerns
* Efficient time-slot conflict resolution
* Scalable design for multiple users & rooms

---

## 🛠️ Tech Stack

| Category   | Technology                        |
| ---------- | --------------------------------- |
| Language   | Java 11                           |
| Build Tool | Maven                             |
| Concepts   | OOP, LLD, Collections, Scheduling |

---

## 🔄 System Flow

```text id="w8j4zb"
User Request → Check Availability
             ↓
     Validate Time Slot
             ↓
   Detect Conflicts
             ↓
     Confirm Booking
             ↓
     Update Schedule
```

---

## 🧪 Sample Use Case

* User requests Room A from 10:00–11:00
* System checks availability
* No conflicts found → booking confirmed
* Another user tries same slot → rejected

---

## 📈 Future Enhancements

* 🌐 REST APIs using Spring Boot
* 🔐 User authentication & roles
* 🗄️ Database integration
* 📊 Analytics (room utilization)

---

## 💡 Learning Outcomes

* Designing scheduling systems
* Handling time-based conflicts
* Implementing scalable backend architecture
* Applying OOP & LLD principles

---
