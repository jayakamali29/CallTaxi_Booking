# 🚖 Call Taxi Booking Application

## 📌 Project Description

This is a Java-based **Call Taxi Booking Application** that simulates a real-world taxi allocation system.

Customers can book taxis available at different points on a linear route.
The system allocates taxis based on distance, availability, and earnings.

This project demonstrates:

* Object-Oriented Programming (OOP)
* Business logic implementation
* Greedy allocation strategy
* Real-time booking simulation

---

## 🛣 Route Details

Points available on route:

A — B — C — D — E — F

* Distance between each point: **15 km**
* Travel time between each point: **1 hour**
* Initial taxi position: **All taxis start at Point A**

---

## 💰 Fare Calculation

* ₹100 for first 5 km
* ₹10 per km after first 5 km

### Example:

For 15 km:

* First 5 km = ₹100
* Remaining 10 km = ₹100
* Total = ₹200

---

## 🚖 Booking Rules

1. A free taxi at the pickup point is allocated first.
2. If no taxi is available at pickup point, nearest free taxi is allocated.
3. If two taxis are at same distance, the one with **lower earnings** is chosen.
4. Taxis charge only from pickup point to drop point.
5. If no taxi is available, booking is rejected.

---

## 🏗 Project Structure

```
CallTaxiBooking/
│
├── Taxi.java          (Bean Class)
├── TaxiService.java   (Service / Business Logic)
└── Main.java          (User Interaction)
```

---

## 🧱 Class Explanation

### 1️⃣ Taxi.java (Bean Class)

Contains:

* Taxi details
* Booking details
* Earnings
* Location tracking

---

### 2️⃣ TaxiService.java (Service Class)

Contains:

* Taxi allocation logic
* Fare calculation
* Distance calculation
* Booking storage
* Display functionality

---

### 3️⃣ Main.java

Contains:

* Menu-driven console interface
* User input handling

---


## 🧠 Algorithm Summary

1. Initialize taxis.
2. On booking request:

   * Check free taxis.
   * Filter taxis that can reach pickup on time.
   * Sort by nearest distance.
   * If tie → choose lowest earnings.
   * Calculate fare.
   * Update taxi details.
3. Store booking.
4. Display taxi details when requested.

Time Complexity:

* O(N) per booking (N = number of taxis)

---

## 📊 Sample Output

```
Taxi-1 is allotted.

Taxi-1 Total Earnings: Rs. 400
BookingID CustomerID From To Pickup Drop Amount
1         1         A   B   9      10   200
3         3         B   C   12     13   200
```


---

## 🚀 Future Enhancements

* Add cancellation feature
* Add waiting charges
* Add multiple city routes
* Add database integration
* Convert to Spring Boot API
* Add GUI version

---


<img width="662" height="483" alt="Screenshot 2026-03-03 205427" src="https://github.com/user-attachments/assets/1c32a6af-7aa9-4345-bc7b-3b1d60d0f22e" />

