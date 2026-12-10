# Mugshei Packaging Estimation V1

Deploy this as a standalone PHP and MySQL application alongside the existing chat module. It uses its own database and staff accounts. An example URL is `https://yourdomain.com/estimation/`.

## 1. Prepare the website in Hostinger

1. In hPanel, open **Websites → Manage** for the website where the module will run.
2. Verify that its HTTPS URL works. The module requires HTTPS on shared hosting.
3. Confirm that the target runs 64-bit PHP 8.2 or later with `pdo_mysql`. If you need to change PHP versions, check the effect on the chat module first. A dedicated subdomain with its own document root and compatible PHP settings is also suitable.

## 2. Create a dedicated database

1. In the website dashboard, open **Databases**, then choose **Add database** or **Management**, depending on the hPanel view.
2. Create an empty MySQL database and user for estimation.
3. Record the database host, full prefixed database name, full prefixed username, and password. The setup page creates the tables automatically.

[Hostinger guide to creating a MySQL database](https://www.hostinger.com/support/1583542-how-to-create-a-new-mysql-database-in-hostinger/)

## 3. Upload the module

1. Open **Files → File Manager** and navigate to the site's `public_html` folder.
2. Upload the ZIP and use **Extract here**. The ZIP contains one top-level folder named `estimation`. Verify that the resulting path is `public_html/estimation/index.php`.
3. If you created a separate subdomain, you can instead put the contents of the `estimation` folder in that subdomain's document root.
4. Verify that the module's `.htaccess` file came through and that existing website and chat files are outside the new installation directory. Remove the uploaded ZIP from the public directory after extraction.
5. If the main website routes subdirectories through WordPress or another application and the module URL opens that application, use the subdomain option or have the site's rewrite configuration exclude the estimation folder.

[Hostinger File Manager guide](https://www.hostinger.com/support/4548688-basic-actions-in-the-file-manager-in-hostinger/)

## 4. Configure the module

1. In the new module directory, copy `config.example.php` to `config.php`.
2. Edit `config.php` with the host, database name, username, and password from step 2. Use `localhost` if that is the host hPanel provides. Keep the values wrapped in single quotes. In a single-quoted PHP value, write an apostrophe as `\'` and a literal backslash as `\\`.
3. Replace the setup-key placeholder with a random secret at least 32 characters long. A password-manager-generated 40-character alphanumeric secret works well. Retain the example currency list or edit it before staff enter real orders.
4. Keep `config.php` readable only as needed by the hosting account and PHP. Avoid creating downloadable copies such as `config.php.bak` in the public directory.

## 5. Set up the first accounts

1. Open the HTTPS module URL and complete the setup form with the setup key, Super Admin name, email, and a password of at least 12 characters.
2. Sign in as Super Admin. Confirm that the sign-in page now replaces the setup form. You can clear the setup key from `config.php` after setup.
3. Open **Accounts** and create the first Admin account. Create separate staff accounts with the CSR, Estimator, Verifier, Production Foreman, Shipper and HR designations.
4. Share each staff member's initial password privately and have them change it from **Password** after their first sign-in. Super Admin and Admin can create accounts, suspend or restore allowed accounts, and reset passwords. A reset or suspension invalidates existing sessions.

## 6. Run an acceptance test

1. **CSR:** Create a USD request. Enter a sample customer, product and specifications.
2. **Estimator:** Open the request, enter a total cost of **700** and an Estimate of **1,000**. Confirm the popup shows a **300** estimated profit and **30%** margin. Submit and confirm the request moves to the unclickable submitted list.
3. **CSR:** Edit the request. Confirm the original specifications and estimate appear in **Old Estimates**. Submit the revised request and have the Estimator enter the same figures on the new revision.
4. **CSR:** Confirm the sale at **1,150** using a test invoice number and a link your Verifier can access. Confirm the **+150 (+15%)** price difference.
5. **Verifier:** Check the test invoice amount and payment status, then approve the sale. Confirm the order enters the Foreman's queue at approval.
6. **Foreman:** Save a production cost of **550**. Confirm the cost is locked and that the Shipper still has no entry. Select **Mark as Dispatched**.
7. **Shipper:** Record a shipping cost of **150**. Confirm the order moves to **Shipping Cost Recorded**.
8. **HR:** Check the invoice number and link, **450** actual profit, and **39.13%** actual margin. Filter by the estimator who submitted the active estimate. Run a second case where costs exceed the sale amount and check for the **Loss** label.
9. **Admin:** Confirm that you can open the operational workspaces and manage staff accounts. Confirm you cannot suspend or reset a Super Admin account.

Use a separate test database if you want to start live operations with clean reporting. Configure the live database and run setup against that database before sharing the live URL.

## Version 1 workflow decisions

- CSRs share the request queue, and estimating, verification, production, and shipping use shared work queues for each designation.
- The CSR can revise an open request until confirming the sale. The confirmed sale stays linked to the active estimate. Invoice amount, Estimate and both actual costs use the request currency.
- The Verifier manually checks the linked invoice and its payment status. Production starts after approval. Recording the production cost locks it, and dispatch is a separate action.
- HR reports counts across currencies and displays money and aggregate margins by currency. The price difference uses the Estimate as the denominator. Actual margin uses the final invoice amount.
- Version 1 has no post-confirmation correction workflow. For testing, use sample orders and record any cases that need a correction or reversal in the next version.

## Back up before updating

Export the module database using phpMyAdmin and retain a copy of the deployed module files and its configuration before replacing any release. Keep credentials, backups and previous ZIPs outside the public web directory. Apply future database changes with the instructions included with that version. Preserve the existing database and configuration when updating a live installation.
