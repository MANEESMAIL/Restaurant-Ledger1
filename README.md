# Restaurant Ledger — Android MVP
Original single-device offline prototype. Android Java WebView wrapper, HTML/CSS/JavaScript interface, localStorage persistence. No network permission. Monetary amounts stored in integer minor units.

## Build APK on GitHub
Create a repository, upload all project files including the hidden .github directory, then open Actions > Build Android APK > Run workflow (or push files). Download the Restaurant-Ledger-APK artifact, unzip it and install app-debug.apk on Android. Enable installation from the relevant source if prompted. Debug signing is for testing only.

## Local build
Install JDK 17, Android SDK 35 and Gradle 8.9; run gradle assembleDebug. Output app/build/outputs/apk/debug/app-debug.apk.

## Scope
Menu and recipes, stock purchases and wastage, order creation and table conflict check, kitchen preparation and bill closure, expense recording, supplier credit repayment, staff directory, aggregate financial reports, copyable JSON backup. Add ingredients before creating recipes. Credit sales are recorded but customer repayment is not implemented. Staff roles are descriptive, not access controls. No formal accounting profit, tax, discounts, receipt printing, backup restore, audit log, encryption, multi-device sync or production signing. Local storage can be lost when app data is cleared. Do not use for live accounts until tested and extended. No APK has been compiled or device-tested here.

## v0.3
In-page edit/delete/void forms replace native JavaScript dialogs. WebChromeClient enabled. Existing storage key and application ID retained. Android build and device testing required.

## v0.4
Itemised kitchen bills and expandable sales, expense, purchase and repayment details. Existing storage key retained.

## v0.6
Native Android PDF/CSV export via document picker and share sheet. Export dates filter exported records only; supplier balances are all dates. Order creation, edit and payment timestamps use device clock; old records without timestamps display Not recorded. Android runtime and build not verified.

## v0.7
Daily Review: date-specific bills, payment totals, pending and voided orders, food sales, PDF/CSV export. Completed bills use payment date. Voids restate original bill date.
