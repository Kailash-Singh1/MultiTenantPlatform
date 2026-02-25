# Multi-Tenant WMS — Complete Working Flow (Plain Text)

This document walks through the entire system from scratch — from the very first setup to delivering a package to a customer's door. Written in plain English so anyone can understand it.


## PART 1: SETTING UP THE SYSTEM (One-Time Setup)

### 1.1 — Superuser Creates the Networks

Before anything can happen, someone needs to set up the system. The superuser is the person who owns the entire platform. Think of them as the god of the system — they can see everything and do everything.

The superuser logs into the system and creates Networks. A Network is like a parent company. For example, YourEasyShop is one network. There could be a second company called "FastShip" as another network. Right now there are 2 networks planned.

When creating a network, the superuser fills in:
- A short code like "YES" for YourEasyShop
- The full company name
- The company logo (this will appear on the Network Dashboard)
- A favicon (the tiny icon that shows up in the browser tab)
- A primary color (like blue for YourEasyShop — this colors the buttons, headers, and overall theme of the Network Dashboard)
- A website URL
- A support email and phone number

So each network has its own visual identity. If YourEasyShop is blue with a globe logo, FastShip could be red with an airplane logo. They look completely different even though they run on the same system.


### 1.2 — Superuser Creates the Network Admin

After creating a network, the superuser creates one key account — the Network Admin. This is the top-level person who will manage everything inside that network. The superuser does NOT create all the internal staff for the network. They only create the admin and hand over the keys.

The superuser assigns the Network Admin to a specific network. So "John" gets assigned to YourEasyShop, and "Sarah" gets assigned to FastShip. John can never see Sarah's data and Sarah can never see John's data.

From this point on, it is the Network Admin's responsibility to build out their own team. The superuser is done with this network.


### 1.3 — Network Admin Creates Destinations

Now the Network Admin logs into the Network Dashboard. When they open the login page, they see their network's branding — YourEasyShop's logo, colors, and theme. This branding is loaded automatically from the backend before the user even types their password.

The Network Admin creates Destinations. A Destination is a country where packages will be delivered. For example, under YourEasyShop, the admin might create:
- Jamaica (code: JAM)
- Cayman Islands (code: GCM)
- Trinidad (code: TRI)
- Barbados (code: BAR)

Each destination gets its own branding that is completely separate from the network's branding:
- Its own logo (maybe Jamaica uses a Jamaican flag-themed logo)
- Its own favicon
- Its own primary color (maybe green and yellow for Jamaica)
- Its own support email and phone number (a local number in Jamaica)
- Its own currency code (like JMD for Jamaican dollars or USD)
- Its own timezone

This is important because when a Jamaican customer opens the website, they should feel like they are using a Jamaican company, not an American one. The branding makes it feel local.


### 1.4 — Network Admin Creates the Destination Admin

When creating a destination, the Network Admin also creates one key account for that destination — the Destination Admin. This is the top-level person who will manage everything inside that destination country. The Network Admin does NOT create all the internal staff for the destination. They only create the admin and hand over the keys.

For example, the Network Admin creates Jamaica and assigns "Marcus" as the Jamaica Destination Admin. Marcus is tied to Jamaica and can only see Jamaica's data.

From this point on, it is the Destination Admin's responsibility to build out their own team inside their destination.


### 1.5 — Destination Admin Creates Their Internal Staff

The Destination Admin (e.g., Marcus in Jamaica) now logs into the Destination Dashboard at jamaica.youreasyshop.com and creates the staff accounts needed to run day-to-day operations in Jamaica:

- Compliance Officers (handle tariff codes and customs paperwork)
- Customer Service agents (help Jamaican customers)
- Delivery Agents (deliver packages in Jamaica)
- Finance staff (handle Jamaica-specific payments)

Each of these staff members is tied to the Jamaica destination. They can only see Jamaica's data. They cannot see Cayman Islands or Trinidad data, even though those destinations are under the same YourEasyShop network.

The Destination Admin is fully responsible for managing their own team — hiring, assigning roles, and controlling permissions within their destination.


### 1.6 — Network Admin Sets Up Network Fees

The Network Admin can also set up a Network Fee. This is a compliance or processing fee that gets charged on every package. It can be:
- A fixed amount (like $5 per package), OR
- A percentage (like 3% of the shipping cost)

This fee is optional. If the network does not set one, packages skip this step entirely. The network admin can also turn it on or off at any time.


### 1.7 — Superuser Creates WMS Staff Accounts

Separately, the superuser creates WMS (Warehouse Management System) staff accounts. These are the people who work in the physical warehouse in the US. They are not tied to any network or destination because the warehouse is shared by everyone.

WMS staff includes:
- Warehouse receivers (scan incoming packages)
- Inspectors (open and inspect packages)
- Storage staff (assign packages to shelves)
- WMS operators (oversee warehouse operations)

WMS staff can see ALL packages from ALL networks and ALL destinations. They do not care which network or country a package belongs to — they just process packages as they arrive.


## PART 2: THE THREE DASHBOARDS AND HOW STAFF LOGS IN

There are three completely separate dashboards. Think of them as three different websites that all connect to the same backend database.


### 2.1 — WMS Dashboard Login

The WMS Dashboard is for warehouse staff. The URL might be something like wms.youreasyshop.com.

When a warehouse worker opens this URL, they see a simple login page with generic warehouse branding. No network or destination branding here — this is the neutral ground where all packages are handled equally.

The worker enters their email and password. The system checks their credentials, confirms they have a WMS role, and logs them in. They now see a dashboard showing all packages in the warehouse — from every network and every destination.


### 2.2 — Network Dashboard Login

The Network Dashboard is for network-level managers. The URL might be something like network.youreasyshop.com.

When a network manager opens this URL, the frontend first calls the branding API to figure out which network this login page belongs to. The page loads with YourEasyShop's logo, colors, and theme. If it were the other network, it would load that company's logo and colors instead.

The manager enters their email and password. The system checks their credentials and returns their network code and role. The frontend now knows this person belongs to YourEasyShop, so it only shows YourEasyShop data. They can see all destinations under their network (Jamaica, Cayman, Trinidad, etc.) but they cannot see anything from the other network.

Remember, the superuser only creates the Network Admin. Once logged in, the Network Admin can create additional network-level staff (like Network Managers) from within the Network Dashboard. They also create destinations and assign a Destination Admin to each one.


### 2.3 — Destination Dashboard Login (Staff)

The Destination Dashboard is for country-level staff AND customers. Each destination has its own URL, like jamaica.youreasyshop.com or cayman.youreasyshop.com.

When a Jamaica compliance officer opens jamaica.youreasyshop.com, the frontend calls the branding API with Jamaica's code. The login page loads with Jamaica's logo, Jamaica's colors, and Jamaica's theme. It looks and feels like a Jamaican company.

The officer enters their email and password. The system returns their destination code (JAM) and role (COMPLIANCE_OFFICER). The frontend now only shows Jamaica-specific data. They see only Jamaican customers' packages. They cannot see Cayman or Trinidad packages.

Remember, the Network Admin only creates the Destination Admin. Once logged in, the Destination Admin can create all the internal staff (compliance officers, customer service, delivery agents, finance) from within the Destination Dashboard.


### 2.4 — Destination Dashboard Login (Customer)

Customers also log into the Destination Dashboard. A Jamaican customer goes to jamaica.youreasyshop.com, sees Jamaican branding, and logs in. But unlike staff, customers can only see their own packages — not all of Jamaica's packages.


## PART 3: THE COMPLETE PACKAGE JOURNEY (START TO FINISH)

Now let us walk through what happens from the moment a customer signs up to the moment they receive their package.


### Step 1: Customer Registers (Destination Dashboard)

A person in Jamaica wants to shop from US stores. They go to jamaica.youreasyshop.com and see a registration page with Jamaica's branding.

They fill in their email and password and click Register. The system immediately sends a 6-digit OTP code to their email. This code is valid for 10 minutes. The customer enters the code to verify their email.

After verification, the customer fills in their profile — full name, phone number, and country. The system now generates their unique account number.

In the old single-tenant system, the account number would be something like GCM-00001. But in the new multi-tenant system, the account number includes the network and destination codes. So this customer gets YES-JAM-00001. The next Jamaican customer gets YES-JAM-00002. A Cayman customer would get YES-GCM-00001. Each destination has its own counter that starts from 00001.

The customer also receives a US warehouse address. This address is the physical warehouse location plus their account number. The account number helps the warehouse identify which packages belong to which customer. For example, the address might be:

    YourEasyShop Warehouse
    123 Warehouse Street, Miami, FL 33101
    Account: YES-JAM-00001

The customer will use this address when shopping online from US stores.


### Step 2: Customer Shops Online and Creates a Pre-Alert (Destination Dashboard)

The customer goes to Amazon, Best Buy, Walmart, or any US online store and places an order. For the shipping address, they enter the warehouse address they received.

While waiting for the package to arrive, the customer can create a pre-alert in the system. A pre-alert is basically a heads-up to the warehouse saying "hey, I have a package coming." The customer enters:
- The tracking number from the online store (like the UPS or FedEx tracking number)
- The store name (e.g., Amazon)
- A description of what they bought (e.g., "iPhone 15 Pro Max")
- The value of the item (e.g., $999)
- Optionally, they can upload invoice files — up to 15 files, each no bigger than 3MB. These can be PDF receipts, screenshots, or photos.

The system saves this pre-alert and links it to the customer's destination (Jamaica). A notification is sent to warehouse staff so they know a package is expected.

At this point, the package status is PREALERTED.

The customer can edit or delete their pre-alert, but only while the package has not yet been received at the warehouse. Once the warehouse scans it in, the pre-alert is locked.


### Step 3: Package Arrives at the Warehouse (WMS Dashboard)

A few days later, a delivery truck from UPS or FedEx arrives at the US warehouse with a bunch of packages. A warehouse receiver logs into the WMS Dashboard (the generic warehouse system with no network branding) and starts scanning packages.

The receiver scans the tracking number on a package. The system now tries to figure out who this package belongs to. Three things can happen:

Scenario A — Pre-alert match found. The system finds a pre-alert with this tracking number. It knows immediately that this package belongs to the Jamaican customer YES-JAM-00001. The system automatically links the package to the customer and generates a unique internal tracking number called a MIA number (like MIA00001). The system also automatically sets the package's network to YourEasyShop and the destination to Jamaica, based on the customer's profile. Status becomes RECEIVED.

Scenario B — No pre-alert, but staff knows the customer. Maybe the customer forgot to create a pre-alert. The warehouse receiver can manually enter the customer's account number (YES-JAM-00001) and link the package. A MIA number is generated. Network and destination are set from the customer's profile. Status becomes RECEIVED.

Scenario C — Completely unknown package. No pre-alert, no idea who it belongs to. The warehouse receiver logs it as an unknown package. It gets a MIA number, but no customer, no network, and no destination are assigned. Status becomes UNKNOWN. The package sits in the warehouse until someone claims it. If a customer later contacts support and says "that is my package," staff can link it to their account and the process continues.

Remember, the warehouse staff sees ALL packages from all networks and destinations. They do not filter by network or destination. Their job is purely physical — receive, inspect, store.


### Step 4: Inspection (WMS Dashboard)

Now the package needs to be inspected. A warehouse inspector picks up the package (identified by its MIA number) and does a physical inspection.

The inspector creates an inspection record in the system and then does the following:

First, they measure the package dimensions — length, width, and height in inches. Then they weigh it in pounds. The system automatically calculates the volumetric weight using the formula: length times width times height divided by 166 (this is the standard air shipping divisor). The chargeable weight is whichever is greater — the actual weight or the volumetric weight. Shipping companies charge by the heavier of the two because a light but huge box takes up a lot of space.

Next, the inspector opens the package and lists every item inside. For each item, they enter:
- Item name (e.g., "iPhone 15 Pro Max")
- Description (e.g., "128GB Space Black")
- Quantity (e.g., 1)
- Value (e.g., $999)
- Country of origin (e.g., China)

They also take photographs of each item for documentation purposes. These photos serve as proof of what was inside the package.

The system automatically calculates shipping costs at this point:
- Freight charge based on a tiered rate table (lighter packages cost less per pound, heavier ones get bulk discounts)
- A flat handling fee of $9.99
- A fuel surcharge of 15% on top of freight plus handling

When the inspector starts adding items, the package status changes to AWAITING_ITEMS. Once the inspection is complete and all items are listed, the status becomes INSPECTED.


### Step 5: Storage (WMS Dashboard)

After inspection, the package needs to be put away in the warehouse. The warehouse is organized into a hierarchy:
- Zones (large sections of the warehouse)
- Racks (shelving units within a zone)
- Bins (individual shelf spots within a rack)

A storage staff member assigns the package to a specific bin — for example, Zone 1, Rack 2, Bin C3 (written as Z1-R2-C3). The system checks whether that bin has enough space and weight capacity for the package. If the bin is too full, the staff picks a different one.

Once stored, the package status changes to WAITING_FOR_INVOICE. The package now sits in the warehouse until the tariff and compliance process is complete.


### Step 6: Tariff and Invoice Review (Destination Dashboard)

Now the process moves from the warehouse to the destination. A compliance officer in Jamaica logs into the Destination Dashboard at jamaica.youreasyshop.com (with Jamaica's branding) and sees all Jamaican packages that are waiting for tariff codes.

The compliance officer cannot see packages from Cayman Islands or Trinidad. They only see Jamaica's packages.

For each item in the package, the officer assigns a tariff code. A tariff code (also called an HS code) is an international standard code that tells customs authorities what the item is and what import duty should be charged. For example, an iPhone might have HS code 8517.13 with a 20% duty rate.

The system has a suggestion feature. The officer can type the item description and the system tries to match it to known tariff codes. The officer can accept the suggestion or manually pick a different code.

The system then calculates the customs duty for each item: item value multiplied by the duty rate. So a $999 iPhone with a 20% duty rate would have $199.80 in customs duty.

The officer can also apply duty waivers if applicable — for example, certain goods might be exempt from duty under trade agreements. In that case, the duty is marked as waived with a reason.

The officer also reviews any invoices the customer uploaded. They can approve or reject these invoices based on compliance requirements.

Once ALL items in the package have tariff codes assigned, the package status automatically changes to SELECT_SHIPPING_OPTIONS. The package is now ready for the customer to choose how they want it shipped.


### Step 7: Customer Selects Shipping Service (Destination Dashboard)

The customer logs back into jamaica.youreasyshop.com and sees that their package is ready for shipping. They now have three options:

Option 1: Airway Express. This is for a single package shipped individually by air. It is the fastest option but also the most expensive. The cost is calculated based on the chargeable weight using a tiered rate table, plus the handling fee, fuel surcharge, and a protection fee that depends on the package weight.

Option 2: Air Consolidation. If the customer has multiple packages in the warehouse, they can group them together into one shipment by air. This saves money because the packages share shipping costs. The customer selects which packages to consolidate — all must belong to the same destination and all must be in the SELECT_SHIPPING_OPTIONS status. The system adds up all the weights and volumes, calculates one combined shipping cost, and adds a small per-extra-package fee ($3.50 per package beyond the first).

Option 3: Maritime Consolidation. Same idea as air consolidation but shipped by sea. This is the cheapest option but takes the longest. Sea freight is calculated at $12 per cubic foot with a minimum of $36. There is an $18 handling fee per package and a $4.20 per extra package fee.

Once the customer selects their shipping option, the system calculates the total cost and the process moves forward.


### Step 8: Network Fee (After Shipping Selection)

Right after the customer picks their shipping type, the system checks whether the network (YourEasyShop) has set up an active network fee.

If a network fee exists, the system creates a fee record for this package. The fee can be a fixed dollar amount or a percentage of the shipping cost. The package status changes to PENDING_NETWORK_FEE. The fee needs to be either paid or waived by the appropriate staff before the customer can proceed to payment.

Once the fee is paid or waived, the package status changes to INVOICE_SENT and the customer can now pay.

If no network fee is set up (or it is turned off), this step is skipped entirely. The package goes directly from shipping selection to INVOICE_SENT.


### Step 9: Customer Makes Payment (Destination Dashboard)

The customer now sees their invoice with the total cost, which includes:
- Shipping cost (freight + handling + fuel surcharge + protection fee)
- Customs duty
- Network fee (if applicable)
- Any admin charges (surcharge, additional fees)
- COD charge (if they choose Cash on Delivery)

The customer has two payment options:

Online Payment via Stripe: The system creates a secure Stripe checkout session. The customer is redirected to Stripe's payment page where they enter their credit or debit card. After successful payment, Stripe sends a webhook back to the system confirming the payment. The package status changes to PAID.

Cash on Delivery (COD): The customer chooses to pay cash when the package is delivered to them in Jamaica. The system records this choice and the package moves forward with payment pending until delivery.

The customer can switch between online and COD payment methods, but only up to 3 times total.

If the customer does not pay within 1 week, the system sends a reminder email. If they still have not paid after 3 weeks, the system automatically marks the package as ABANDONED through a daily cron job. Abandoned packages are essentially given up on.

After successful payment, the status becomes PAID.


### Step 10: Authorization (Destination Dashboard)

Now a destination staff member (like the Destination Admin or a senior compliance officer) reviews the package one final time before it is cleared for shipping. This is the authorization step — a quality control gate.

The staff member checks:
- Was the inspection done properly?
- Are all tariff codes correctly assigned?
- Has the payment been confirmed?
- Is everything in order for customs?

If everything looks good, the staff member authorizes the package. The status changes to AUTHORIZED. This means the package is now officially cleared to be shipped from the US warehouse to the destination country.

This authorization step happens in the Destination Dashboard, so only destination staff can authorize packages belonging to their destination.


### Step 11: Pre-Manifest and Bagging (Network Dashboard)

Now the process moves to the Network Dashboard. A network manager at YourEasyShop logs in and sees all authorized packages across all destinations under YourEasyShop.

The network manager creates a Pre-Manifest. This is a batch of packages that will be shipped together. The pre-manifest gets a unique number like MNF00001.

Within the pre-manifest, the manager creates bags. A bag is a physical container that holds multiple packages. Each bag gets a unique number like BAG-A1B2C3D4. A single bag can hold up to 100 packages.

The manager then scans authorized packages into bags. They scan the MIA number of each package and assign it to a bag. If a package is too large to fit in a regular bag, it gets marked as a "large item" and gets its own dedicated bag (one item per bag).

Once a bag is full, the manager closes it. A closed bag cannot accept any more packages. The manager can also export the pre-manifest as a CSV file that lists every item in every package — this is used for customs documentation.

Important: A pre-manifest only contains packages from the same network. YourEasyShop packages and FastShip packages are never mixed in the same pre-manifest.


### Step 12: Manifest — Official Shipping Document (Network Dashboard)

The network manager now finalizes the pre-manifest into an official Manifest. This is the legal shipping document.

For air shipments, the manifest includes an Airway Bill (AWB) number. For sea shipments, it includes a Bill of Lading number. The manifest inherits the number from the pre-manifest (MNF00001).

When the manager clicks "Finalize," the system does the following in one atomic operation (all or nothing):
- Finds every package in every bag of this manifest
- Changes every single one of them to IN_TRANSIT_TO_COUNTRY_DESTINATION status
- Records the status change in the tracking history for each package
- Sends notifications to all affected customers telling them their package is on the way

The manifest can also be exported as a CSV file with full package details, inspection data, and customs information. This file goes to the shipping carrier and customs authorities.

The packages are now physically loaded onto a plane or ship and sent to the destination country.


### Step 13: Customs Clearance (Destination Dashboard)

The packages arrive in Jamaica. A destination staff member at jamaica.youreasyshop.com (seeing only Jamaica's data) processes the customs clearance.

Two outcomes are possible:

Customs Cleared: Everything is fine. The customs officer marks the manifest as cleared. All packages in that manifest change status to CUSTOM_CLEARED and then immediately to ARRIVED_AT_STORE, meaning they are at the local facility in Jamaica ready for delivery. Customers receive a notification that their package has arrived.

Customs Delay: Something is wrong — maybe customs wants to inspect certain items more closely, or there is a documentation issue. The staff marks it as delayed with a reason (e.g., "Additional documentation required for electronics"). All packages change status to CUSTOM_DELAY. Customers are notified about the delay and the reason.

Once a delayed package eventually clears customs, staff updates it to CUSTOM_CLEARED and then ARRIVED_AT_STORE.


### Step 14: Delivery (Destination Dashboard)

The final step. The package is now at the local facility in Jamaica and ready to be delivered to the customer. Destination staff manages the delivery process.

There are three delivery methods:

Home Delivery: A delivery driver is assigned to the package. The staff enters the driver's name and the delivery route. The package status changes to OUT_FOR_DELIVERY. The driver goes to the customer's address and delivers the package. They take a photo as proof of delivery and upload it to the system. Status changes to DELIVERED.

Pickup from Store: The customer is notified that their package is available for pickup at a designated location (like a local YourEasyShop office in Kingston). The customer goes there, shows their ID or account number, and staff hands over the package. Status changes to DELIVERED.

Smart Locker Pickup: The customer is sent a code. They go to an automated locker, enter the code, and the locker opens with their package inside. Status changes to DELIVERED.

Once the status is DELIVERED, the package journey is complete. The customer has their item.


## PART 4: THE COMPLETE STATUS CHAIN

Here is every status a package goes through in the normal happy path:

1. PREALERTED — Customer created a pre-alert, package not yet at warehouse
2. RECEIVED — Package arrived at warehouse and was scanned in
3. AWAITING_ITEMS — Inspection started, inspector is adding items
4. INSPECTED — Inspection complete, all items listed
5. WAITING_FOR_INVOICE — Package stored in warehouse, waiting for tariff review
6. SELECT_SHIPPING_OPTIONS — Tariff codes assigned, customer can choose shipping
7. PENDING_NETWORK_FEE — Customer selected shipping, waiting for network fee to be paid or waived
8. INVOICE_SENT — Network fee handled, invoice sent to customer for payment
9. PAID — Customer paid the shipping and duty costs
10. AUTHORIZED — Destination staff approved the package for shipping
11. IN_TRANSIT_TO_COUNTRY_DESTINATION — Package is on a plane or ship heading to the country
12. CUSTOM_CLEARED — Package passed customs inspection
13. ARRIVED_AT_STORE — Package is at the local facility, ready for delivery
14. OUT_FOR_DELIVERY — Driver is on the way to deliver (home delivery only)
15. DELIVERED — Customer received their package

Alternative statuses that can happen at various points:
- UNKNOWN — Package arrived but no one knows who it belongs to
- ON_HOLD — Customer asked to pause their shipment
- ABANDONED — Customer did not pay within 3 weeks
- CUSTOM_DELAY — Package held at customs for additional review
- DAMAGED — Package was damaged
- RETURNED — Package sent back
- CANCELLED — Shipment cancelled


## PART 5: DATA ISOLATION RULES

This is critical for security and privacy. Every single API call in the system respects these rules:

Superuser sees everything. They can view and manage all networks, all destinations, all customers, all packages. They are the only ones who can create networks.

WMS staff sees all packages regardless of network or destination. But they can only perform warehouse operations — receiving, inspection, storage. They cannot authorize packages, manage manifests, or handle payments.

Network Admin and Network Manager see only their own network's data. If they belong to YourEasyShop, they see all YourEasyShop destinations (Jamaica, Cayman, Trinidad) but nothing from the other network. They handle pre-manifests, manifests, and network-level fees.

Destination staff (Destination Admin, Compliance Officer, Customer Service, Delivery Agent, Finance) see only their own destination's data. A Jamaica compliance officer sees only Jamaica packages. They handle tariff review, authorization, customs clearance, and delivery for their destination only.

Customers see only their own packages. A customer with account YES-JAM-00001 can only see packages linked to that account. They cannot see other Jamaican customers' packages.


## PART 6: NOTIFICATIONS

Throughout this entire process, people get notified at every important step. There are three notification channels:

Push Notifications: Sent to mobile phones via Firebase Cloud Messaging. Both staff and customers can receive these if they have the mobile app installed.

Real-time WebSocket Updates: The web dashboard shows live updates without needing to refresh. When a package status changes, anyone looking at that package in the dashboard sees the update instantly. Staff uses a one-time ticket system to establish the WebSocket connection securely.

Email: Used for critical events like payment reminders (after 1 week of non-payment), abandonment notices (after 3 weeks), and delivery confirmations.

Notifications are scoped just like data:
- WMS staff gets notified about all warehouse events (new packages received, inspections, etc.)
- Network staff gets notified only about their network's events
- Destination staff gets notified only about their destination's events
- Customers get notified only about their own packages


## PART 7: ACCOUNT NUMBER FORMAT

The old system used a simple format: GCM-00001, GCM-00002, GCM-00003, etc.

The new multi-tenant system uses: NETWORK_CODE-DESTINATION_CODE-NUMBER

Examples:
- YES-JAM-00001 (first customer in YourEasyShop Jamaica)
- YES-JAM-00002 (second customer in YourEasyShop Jamaica)
- YES-GCM-00001 (first customer in YourEasyShop Cayman Islands)
- NET2-BAR-00001 (first customer in Network2 Barbados)

Each destination has its own independent counter. Jamaica starts at 00001, Cayman starts at 00001, Trinidad starts at 00001. They do not share numbers.
