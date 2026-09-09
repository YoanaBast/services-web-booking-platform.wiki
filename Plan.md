## Customer wants a website where customers will book handymen in Hungary. 

# To specify

## Style
- prototype is vibe coded, customer to request a real style [check free styles here](https://www.figma.com/files/team/1592299713846933209/resources/community/search?query=website&resource_type=files&editor_type=all&price=all&sort_by=relevancy&fuid=1592299711259070594)

## Matching system

### How to match users with workers
- worker sets cities they work in; customer sets city they need work done in; if customer city matches one of the worker cities and the worker matches the criteria (price range, tasks they can perform) it's a match\
- No match option - user sees all workers and books wherever they like

### Booking 
- User clicks book now - pending, worker has to accept the booking in ? time frame? (without worker confirmation we don't know if they will show up or no)

### How will the site owner profit
- workers can pay "rent" to be listed on the site and have their bookings managed - may need to implement payments in the site
- would customers pay to the handymen directly or pay in the site (owner can take a bit more from the customer and profit from the difference) - may need to implement payments in the site

### Invoices 
- owner to research Hungarian laws and advise in what circumstances an invoice would be needed. Most booking sites don't send invoices, I believe those are for freelance work and being a middle-man is likely in another legal category
- if invoices are needed, we may need to implement SAP, but that may be an overkill, as SAP does a lot more and we may be able to set up our own solution that creates the invoice, sends it to the worker to sign (if needed), then sends it to the customer.

### how would we protect users
- user paid online worker did not show up
- worker showed up but did not complete the work/broke something/harassed the user - there is a good reason to not pay them and even compensate the customer

### how would we protect workers 
- worker promised cash payment but did not pay after the work was completed
- user paid online but is trying to get a refund in an attempt to scam the worker (false claims); how do we know who to believe in this case - should workers take before/after photos, should they carry a document that the user signs after service stating they are happy, etc. 

## Models
### Shared person
- authentication and edit profile
- name
- function ?(worker, customer, accountant)

### Customer (Shared person ?)
- contact info: email, phone
- address
-history of booked appointments
- authentication - should users register to book?
- city?
- revere rating? (should workers rate customers too)


### Worker (Shared person)
- profession
- tasks they can perform + prices
- reviews
- number of completed appointments, rating in % of work done
- availability 
- city?

### Appointment
- customer
- worker (should we be able to book multiple workers here?, how would they be split) 
- location
- time
- task(s)
- price
- documents ? (for invoice)
- pictures ? (for proof of work)


### ? Accountant (Shared person)
- access to add/edit/delete documents related to the appointment



