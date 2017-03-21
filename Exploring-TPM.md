## Introduction

The site has four types of user: office (also referred to as staff), contractor, admin, customer.

To explore how the app works you will need two accounts, office and contractor. To get an office account sign up as normal and then admin will upgrade you to a staff member. To get a contractor account you will need a separate email address and admin will need to create a completely new account for you.

It is generally intended the staff accounts are accessed via a desktop and the contractor via a mobile or tablet device.

## Getting Started

A new customer calls the office and the staff member needs to book a job. Firstly, identify the service required and the schedule will give each contractor's availability and prices. To assign a booking you will need an active customer, service address and service required so select or create a customer first. You can then click "assign job" on any available timeslot.

The customer will receive an email asking for confirmation of the booking request, this confirms both the hourly rate and validates their email address before any work is done. 

### Status Codes

Each booking is assigned a status code to monitor its progress. I.e. when it's first assigned it has status code 1, when the customer confirms but we are waiting for the contractor to accept it has status code 2.

ToDo: When the customer confirms the booking request we need to send a notification to the contractors mobile phone so they can accept the booking. Contractors only have 30 minutes to accept so an email is not sufficient. Therefore we need a class written to send notifications when things happen. So connect to a 3rd party API.

## Contractor Job Management

Contractors can view all bookings either on the Bookings page or on their schedule. After they have accepted a job they can use the View Jobs page to:

* Notify the office and customer they are on their way
* Record when the start, pause or finish each visit
* Add notes to the job
* Submit a Job Report

When submitting a job report they can either enter the time spent in minutes manually or use the recorded timesheet.

## Job Review and Sending Invoices

Staff can view all bookings. Completed bookings need to have invoices sent but we want to review them first so they must be sent manually. There is also the option to request the customer reviews the draft invoice before it is actually finalised. This allows the staff to get customer feedback on problem jobs or where they might seem expensive. Or maybe the contractor has indicated that there were issues still to be resolved.

Currently invoices are sent with our bank details for making payment.

ToDo: Integrate to accept debit card payments. 