# My Saga Research Notes - By Kapil Verma

## What is Saga Pattern?
Saga = Distributed Transaction without 2-Phase Commit (2PC).
Ek bada kaam ko chhote-chhote steps me tod do, har step ka apna local transaction hota hai.

## Example - Trip Booking (This Repo)
1. Book Flight - Success
2. Book Hotel - Success
3. Book Cab - Fail (No Cab)
=> Rollback: Cancel Hotel + Cancel Flight = Compensating Transaction

## 2 Types
1. Orchestration: Ek Boss (Orchestrator) sabko order deta hai - Camunda jaisa
2. Choreography: Koi Boss nahi, sab Event sun ke kaam karte hain

## Why Not 2PC?
2PC me sab database lock ho jate hain, slow ho jata hai.
Saga me har service free rehti hai, fail hone pe Rollback kar deti hai.

## My Learning
- Repo: berndruecker/trip-booking-saga-java
- Stack: Java + Camunda + Spring Boot
- Use Case: Travel Booking, E-commerce Order, Payment Flow
