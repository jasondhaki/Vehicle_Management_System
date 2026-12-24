# Vehicle Management System

A terminal program for tracking vehicles in a parking facility, written in C as a CSE course project in Spring 2025.

## Features

- Register a vehicle with its ID, type (bike, car or truck) and entry time
- Remove a vehicle
- List every vehicle in the facility
- Search by vehicle ID
- Update an entry time

## What it practises

Arrays, functions, conditionals and pointers in C.

## Run it

The program uses `windows.h` and `conio.h`, so it needs Windows and a C compiler such as MinGW.

```bash
git clone https://github.com/jasondhaki/Vehicle_Management_System.git
cd Vehicle_Management_System
gcc Vehicle_Management_System.c -o vehicle_management
vehicle_management
```

## Limitations

- Records are kept in memory only and are lost when the program closes.
- It holds up to 100 vehicles.
