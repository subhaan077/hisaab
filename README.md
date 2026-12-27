![Hisaab for Android. Illustrated example of Ahmed paying Rs. 300 toward a Rs. 1,000 balance.](./hisaab.svg)

<p align="center">
  <a href="https://github.com/subhaan077/hisaab/releases/latest/download/Hisaab.apk"><strong>Download Android APK ↓</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/subhaan077/hisaab/releases/latest">Latest release</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/subhaan077/hisaab/releases">All versions</a>
</p>

# Hisaab

Hisaab helps roommates and friends answer one question after a shared expense — **who still owes whom, and how much?** Keep a separate *khata* (shared ledger) for your hostel room, apartment or trip. Everyday calculations work offline without an account.

**Android 8.0+** · English, Roman Urdu and Urdu · PKR, USD, EUR and GBP

**[Version 2.2.1](https://github.com/subhaan077/hisaab/releases/tag/v2.2.1)** keeps instalments visible when a new bill changes the balance. If you owed Rs. 1,000, paid Rs. 500 and then shared another Rs. 200 expense equally with the same friend who covered it, you now owe Rs. 600. Payments shows the Rs. 500 paid and the extra Rs. 100 separately.

[Read the case study](https://subhaan077.github.io/hisaab.html) · [Watch the 30-second walkthrough](https://subhaan077.github.io/hisaab.html#demo)

## Inside Hisaab

<p align="center">
  <a href="screenshots/khata-phone-light-home.jpg"><img src="screenshots/khata-phone-light-home.jpg" width="31%" alt="Personal balance and payment arrows"></a>
  <a href="screenshots/khata-phone-dark-expense.jpg"><img src="screenshots/khata-phone-dark-expense.jpg" width="31%" alt="Quick chai expense in dark mode"></a>
  <a href="screenshots/khata-phone-light-payments.jpg"><img src="screenshots/khata-phone-light-payments.jpg" width="31%" alt="Pending payments with a partial repayment"></a>
</p>

[Explore all 70 screen captures](GALLERY.md) · [Desktop view](screenshots/khata-desktop-dark-payments.jpg) · [Roman Urdu](screenshots/khata-phone-light-roman.jpg) · [Urdu](screenshots/khata-phone-light-urdu.jpg)

## A hostel mess bill, from dinner to payday

Ali pays **Rs. 3,000** for dinner with Ahmed and Hassan. They split the bill equally. Ali has covered his own Rs. 1,000 share, so only two people need to pay him back.

| Who pays whom | Share owed | Paid so far | Remaining |
| --- | ---: | ---: | ---: |
| Ahmed → Ali | Rs. 1,000 | Rs. 300 | **Rs. 700** |
| Hassan → Ali | Rs. 1,000 | Rs. 0 | **Rs. 1,000** |

Ali is still owed **Rs. 1,700** in the screenshots. Ahmed’s Rs. 700 is one part of that total. The additional Rs. 200 shown in the payment preview is an unsaved draft. At the end of the month, the roommates can carry that balance into their next khata. The new month starts with **Rs. 0 spent** because dinner was already counted last month.

## Where it helps

| Situation | What to do in Hisaab |
| --- | --- |
| A friend skipped dinner | Open **Shared by everyone** and select only the people who ate. |
| Two friends shared a taxi on a group trip | Select the two riders and enter custom shares if they agreed on different amounts. |
| Rent and WiFi come due every month | Select **Repeat monthly** on an equal group expense. Review each bill before it counts. |
| A roommate moves out | Remove them from future splits while keeping their past expenses and outstanding balance. |
| Someone pays in instalments | Use **Payments → Partial payment** for each amount received. Use **Undo payment** to correct a mistake. |

## Inside the offline ledger

```mermaid
flowchart TD
  UI[React interface in Android WebView] --> Logic[JavaScript ledger]
  Logic --> Records[(Local records)]
  Records --> Backup[Optional file backup]
  Logic --> Statement[Monthly statement]
```

A khata groups members, expenses and repayments. Payments reduce outstanding balances without changing the original dinner cost. Carrying balances forward locks the old ledger. The [release notes](https://github.com/subhaan077/hisaab/releases/latest) describe verification and remaining device tests.

## Start your first khata

1. [Download Hisaab.apk](https://github.com/subhaan077/hisaab/releases/latest/download/Hisaab.apk) on your Android phone and open the file to install it. For an existing installation, back up your khatas and choose **Update**.
2. Create a khata, choose the number of people and add their names. Tap **Me** beside your name to see your personal balance on Home.
3. Tap **Add expense**, enter the amount, choose who paid and check who shared it. Tap **Save**.
4. Check the arrows on Home. When money changes hands, open **Payments** and record it there. Hisaab tracks repayments. The actual transfer happens outside the app.

## At the end of the month

Open **Menu → Khata settings → New month**.

- **Start fresh** leaves pending payments in the previous khata.
- **Carry forward** moves pending balances into the new khata and locks the old one. Check the old entries first.

For a monthly khata, open **Payments → Monthly statement** to review the opening balance, expenses and payments before exporting a PDF.

## Sharing and backups

**Share a summary** from Payments using WhatsApp, copied text or a PDF. To share a whole khata, including its history, open **Menu → Share khata**. You can exchange a file or use Bluetooth on paired Android phones. For Bluetooth, start **Receive** first, then **Share live** on the other phone. Keep both apps open and review the incoming khata before saving it.

**Protect your records** with **Menu → Backup & restore**. Hisaab keeps up to three previous local saves. For protection against losing your phone, keep a separate backup elsewhere. Optional automatic file backup updates the same readable file each time, so choose a private location.

---

Built by [Subhaan](https://github.com/subhaan077) with React, JavaScript and Java for Android. This repository hosts the public guide and Android releases. The application source is private.
