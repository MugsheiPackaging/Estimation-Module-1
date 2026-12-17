Mugshei Packaging Estimation V1.2

Deploy this as a standalone PHP and MySQL application alongside the existing chat module. It uses its own database and staff accounts. An example URL is https://yourdomain.com/estimation/.

Upgrade directly from V1 to V1.2

V1.2 includes the V1.1 changes. Use this guide to upgrade from V1 in one step.

Pause use of the estimation module while upgrading. Back up its database through phpMyAdmin and download a copy of the deployed estimation folder, including the original config.php.

In phpMyAdmin, select the existing estimation database. Open SQL and run the two statements below once for a V1 database. If the database already has a username column and a deleted_at column, skip the ALTER statement. Run the UPDATE if any old email-based logins still remain in the username column.

ALTER TABLE me_users
    CHANGE COLUMN email username VARCHAR(190) NULL,
    ADD COLUMN deleted_at DATETIME NULL AFTER active;

UPDATE me_users
SET username = CONCAT('staff-', id)
WHERE username LIKE '%@%';

This gives existing accounts usernames based on their IDs, such as staff-1. Existing passwords, roles, account statuses, order history and invoice records carry over. To find the usernames, run SELECT id, name, username, role FROM me_users ORDER BY id;. Share each person's username privately.

Extract the V1.2 ZIP, then replace the shipped files in the deployed estimation directory with their V1.2 counterparts, including the assets files and .htaccess. Keep the deployed config.php and database connection.

Reload the page and sign in as Super Admin with the new username and existing password. Check Accounts, then open the operational queues to verify the new Actions column. Use sample records for deletion tests.

If rolling back, restore both the V1 application files and the database backup taken before the upgrade. Restore on a test copy first if staff already entered new records in V1.2.

Fresh installation

1. Prepare the website in Hostinger

In hPanel, open Websites → Manage for the website where the module will run.

Verify that its HTTPS URL works. The module requires HTTPS on shared hosting.

Confirm that the target runs 64-bit PHP 8.2 or later with pdo_mysql. If you need to change PHP versions, check the effect on the chat module first. A dedicated subdomain with its own document root and compatible PHP settings is also suitable.

2. Create a dedicated database

In the website dashboard, open Databases, then choose Add database or Management, depending on the hPanel view.

Create an empty MySQL database and user for estimation.

Record the database host, full prefixed database name, full prefixed username, and password. The setup page creates the tables automatically.

Hostinger guide to creating a MySQL database

3. Upload the module

Open Files → File Manager and navigate to the site's public_html folder.

Upload the ZIP and use Extract here. The ZIP contains one top-level folder named estimation. Verify that the resulting path is public_html/estimation/index.php.

If you created a separate subdomain, you can instead put the contents of the estimation folder in that subdomain's document root.

Verify that the module's .htaccess file came through and that existing website and chat files are outside the new installation directory. Remove the uploaded ZIP from the public directory after extraction.

If the main website routes subdirectories through WordPress or another application and the module URL opens that application, use the subdomain option or have the site's rewrite configuration exclude the estimation folder.

Hostinger File Manager guide

4. Configure the module

In the new module directory, copy config.example.php to config.php.

Edit config.php with the host, database name, username, and password from step 2. Use localhost if that is the host hPanel provides. Keep the values wrapped in single quotes. In a single-quoted PHP value, write an apostrophe as \' and a literal backslash as \\.

Replace the setup-key placeholder with a random secret at least 32 characters long. A password-manager-generated 40-character alphanumeric secret works well. The supported currencies for new requests are defined in the application.

Keep config.php readable only as needed by the hosting account and PHP. Avoid creating downloadable copies such as config.php.bak in the public directory.

5. Set up the first accounts

Open the HTTPS module URL and complete the setup form with the setup key, Super Admin name, username, and a password of at least 12 characters.

Sign in as Super Admin. Confirm that the sign-in page now replaces the setup form. You can clear the setup key from config.php after setup.

Open Accounts and create the first Admin account. Create separate staff accounts with the CSR, Estimator, Verifier, Production Foreman, Shipper and HR designations.

Share each staff member's initial password privately and have them change it from Password after their first sign-in. Super Admin and Admin can create accounts, suspend or restore allowed accounts, reset passwords, and delete users. A reset, suspension, or deletion invalidates existing sessions. Admin cannot manage Super Admin accounts. Staff history retains the names of deleted users where they were associated with work.

6. Run an acceptance test

CSR: Create a USD request. Enter a sample customer, product and specifications.

Estimator: Select Add Estimate in the Actions column, enter a total cost of 700 and an Estimate of 1,000. Confirm the popup shows a 300 estimated profit and 30% margin. Submit and confirm the request moves to the unclickable submitted list.

CSR: Edit the request. Confirm the original specifications and estimate appear in Old Estimates. Submit the revised request and have the Estimator enter the same figures on the new revision.

CSR: Select View Estimate to open the submitted quote and margin. Then select Confirm Sale and enter 1,150 using a test invoice number and a link your Verifier can access. Confirm the +150 (+15%) price difference.

Verifier: Select Verify, then check the test invoice amount and payment status, then approve the sale. Confirm the order enters the Foreman's queue at approval.

Foreman: Select Add Production Cost and save a cost of 550. Confirm the cost is locked and that the Shipper still has no entry. Open Dispatch when the order is ready, then select Mark as Dispatched.

Shipper: Select Add Shipping Cost and record a cost of 150. Confirm the order moves to Shipping Cost Recorded.

HR: Check the invoice number and link, 450 actual profit, and 39.13% actual margin. Filter by the estimator who submitted the active estimate. Run a second case where costs exceed the sale amount and check for the Loss label.

Admin: Confirm that you can open the operational workspaces and manage staff accounts. Confirm you cannot suspend or reset a Super Admin account.

Use a separate test database if you want to start live operations with clean reporting. Configure the live database and run setup against that database before sharing the live URL.

Test administrative actions

Use a sample account to test Suspend, Restore, and Delete User. Confirm that the deleted user is removed from the account list and signed out. A new account may reuse that username.

Open a sample record from Requests or Reports as Super Admin or Admin. Delete Estimate clears the current unsold estimate and sends the request back to the estimator. Delete Request removes an unsold request and all its revisions. A confirmed sale and the estimate tied to it remain available for reporting. An older estimate can be deleted from Old Estimates while the prior product details remain visible.

Create a new estimate request and check that PKR is absent and that currencies such as GBP, CAD, AUD, JPY and AED are available. Historical PKR records retain their original currency.

Version 1.1 workflow decisions

CSRs share the request queue, and estimating, verification, production, and shipping use shared work queues for each designation.

The CSR can revise an open request until confirming the sale. The confirmed sale stays linked to the active estimate. Invoice amount, Estimate and both actual costs use the request currency.

The Verifier manually checks the linked invoice and its payment status. Production starts after approval. Recording the production cost locks it, and dispatch is a separate action.

HR reports counts across currencies and displays money and aggregate margins by currency. The price difference uses the Estimate as the denominator. Actual margin uses the final invoice amount.

Version 1.1 retains confirmed sale records and their associated estimates. For testing, use sample orders and record any cases that need a correction or reversal in the next version.

Back up before updating

Export the module database using phpMyAdmin and retain a copy of the deployed module files and its configuration before replacing any release. Keep credentials, backups and previous ZIPs outside the public web directory. Apply future database changes with the instructions included with that version. Preserve the existing database and configuration when updating a live installation.
