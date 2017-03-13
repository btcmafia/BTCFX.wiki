To explore how the site works you will need a couple of different accounts - one as a staff member and one as a contractor. The contractor account is intended to be used primarily on a mobile phone whereas the staff is intended for a desktop. 

For the staff account just register as normal and I will upgrade you to a staff member. You will then be able to create another account as a contractor but it's probably better if I do it for you so give me an alternative email address and I will do it. At the same time I will authorise you to do certain jobs for customers.

When you first sign into the contractor account you will need to choose which jobs out of what I authorised that you want to do, as it's a test account just select them all. Then on the schedule you can mark yourself as available for up to three jobs per period. 

Within the staff account you start on the schedule page where you assign jobs to available contractors. You can select a service and view availability but you can't assign a job until you have an active customer and service address so either create a new customer or search for one and make it active. I am recording this active data in a DB collection called active_datas with the session cookie as the index.

When a job has been assigned the customer receives an email asking for confirmation, only after clicking the link does it appear it the contractors schedule, who then also needs to confirm the job. There is currently no notification to the contractor given because I would prefer they receive a mobile push notification rather than email, which you will implement in the next milestone.

In any case, the unconfirmed job now appears in the contractors schedule and on the booking page. The booking page is where the contractor updates the job status and (not yet implemented) submits the job report which sends an invoice.

The layout of the code is quite straight forward. Contractors logic is in the ControllersContractors.php controller, customers in ControllersCustomers.php staff is in ControllersOffice.php.

Bookings have their own controller because the page is shared amongst the different user groups.

There is very little validation done in the models, something that needs looking at in the future.

The site is using bootstrap css which we don't need to worry about too much. However, we do need to look at a consistent way of laying out forms. Although I think we can probably use someone else for the front end development.