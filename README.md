# Health Hub

Med Watch, Doctor Watch and Health Card together: up to 8 people, one summary sheet for each.

**Features included: everything in Med Watch, Doctor Watch and Health Card ($5 each if bought alone) is built into Health Hub for $10 in total. Do not buy those three separately.**

This edition handles up to 8 people.

### Quick start (about 5 minutes)
1. Install Health Hub from the plugin store and wait about a minute. A node called **Health Hub Controller** appears in your node list.
2. Open the plugin's **Configuration** page (Plugins, then Health Hub, then Configuration).
3. The alert rows (**phone_alerts**, **alexa_alerts** and friends) are at the top: set **phone_alerts** to `yes` if you want messages on your phone (see "Turning on alerts" below). Then find the row **person1_name**, type a first name, for example `Emma`, and press **Save Changes**.
4. Within a minute the person's nodes appear in your node list (see "What you will see" below). Open the plugin's Configuration again and fill in more rows: a birthday, your first medicine, conditions and allergies and a doctor.
5. Press **Save Changes** after every change. The nodes update on their own, and nodes for anything you remove disappear.
6. Press **Send Test Alert** on the controller to check that your phone (and Alexa, if you turn it on) get a message.
7. **To add more people**, type the total number (for example `2`) in **number_of_people_refresh_after_save** at the top, Save, and reload the page. A set of rows appears for each person. Up to 8 people fit in Health Hub.

If a row you need is not listed on the Configuration page, add it: press **Add Custom Parameter**, type the row's name exactly as shown in this guide (for example `person1_med3_name`), type its value, and Save.

### What you will see
In the node list you will find:
- **Health Hub Controller**: the plugin itself, with **Update Now**, **Restart Plugin** and **Send Test Alert**. **People** shows how many people are set up.
- One node for each **person**, named just with the person's name (for example **Emma**): their status, age and a summary of their medicines, refills and appointments.
- One **medicine** node for each medicine, named like **Emma Med Vitamin D**: status (**Not Due**, **Dose Due**, **Taken**, **Missed Dose**, **Course Finished**), pills left, days left, taken today, next dose and **Refill** (**No Refill Needed**, **Refill Soon**, **Out Of Pills**).
The medicine node also shows what the medicine is for, its notes, who prescribed it and the pharmacy, if you filled those rows.
The person's own status shows **On Track**, **Dose Due**, **Missed Dose**, **Refill Soon** or **Nothing Entered**.
- One **Health Card** node per person, named like **Emma Health Card**: conditions, allergies, surgeries, blood type, height, and the latest blood pressure, blood sugar and weight. Its status is **No Readings**, **In Range** or **Out Of Range**.
- One **doctor** node per doctor, named like **Emma Doctor Kim**: the kind of doctor, phone number, last visit, next appointment or checkup date, days until it, a status (**No Appointment**, **Later**, **Due Soon**, **Tomorrow**, **Today**, **Passed**, **Overdue**), the questions to ask, what to bring, and the referral status and expiry.
- One **Care Info** node per person (**Emma Care Info**) with the pharmacy, insurance and emergency contact, when you fill those rows in.
- One **reminder** node for each vaccine or checkup you list (flu shot, tetanus booster, dentist, eye exam), named like **Emma Flu shot**: when it is due, when you last had it, and a status (**Later**, **Due Soon**, **Tomorrow**, **Today**, **Overdue**).

### Turning on alerts, step by step
The alert rows are at the top of the Configuration page, right after **number_of_people_refresh_after_save**.

**To your phone (UD Mobile):**
1. Install UD Mobile on your phone and sign in to the same account as your eisy.
2. In this plugin's Configuration, set **phone_alerts** to `yes` and press **Save Changes**.
3. Press **Send Test Alert** on the controller. A test message should arrive on the phone in a few seconds.
4. Optional: to send alerts to one UD Mobile group only (for example only the parents' phones), type the group's name in **alert_group**. Leave it empty to alert all your phones.
5. Optional, for another person's alerts to go to a different group (a caregiver, a grandparent): in **alert_groups** type `Emma=Parents`, which sends everything about Emma to the group called Parents. Several: `Emma=Parents, Tom=Grandma`.

**To an Alexa speaker:**
1. Install the Alexa Devices plugin from the store (version 2.1 or newer; 2.2 or newer if you want to choose one speaker) and finish its setup. Without it, spoken alerts cannot work.
2. In this plugin's Configuration, set **alexa_alerts** to `yes` and Save.
3. Optional: type the speaker's name (or its number in the Alexa Devices list) in **alexa_device**. Empty means every speaker.
4. Press **Send Test Alert**. The speaker should say the test message.

**What you are alerted about:**
- **Dose due** at each dose time, and **missed dose** if it is still not taken after **missed_after_minutes** (default 120).
- **Refill soon** about **refill_reminder_days** (default 15) days before the pills run out, and **out of pills**.
- **Course finished** when a temporary medicine (such as an antibiotic) is done.
- **Reading out of range**, when a blood pressure or blood sugar reading is outside the limits you typed in **bp_limit** and **sugar_range**. With no limits typed there are no range alerts.
- **Visit coming up** (within the days in the remind row), **appointment tomorrow** and **appointment today**, with a reminder to bring the medication list and your questions to ask.
- **What to bring**, the evening before an appointment at the time in **prep_alert_time**.
- **Referral ending soon**, **referral expired** and **referral not approved yet**, from the referral rows on a doctor.
- **Checkup overdue**, when a checkup worked out from the last visit and the every row has passed with no visit recorded.
- **Vaccine or checkup due soon, due tomorrow, due today or overdue**, for the reminders (flu shot, tetanus booster, dentist, eye exam).

Alerts are sent when something changes (for example a dose becomes due), not over and over. You can reword them: **alert_message** and **alexa_message** replace the wording (use `{what}` where the alert text should go).

### Alerts
- **phone_alerts** = `yes` sends alerts to UD Mobile. **alert_group** (optional) is the UD Mobile group to use.
- **alexa_alerts** = `yes` speaks alerts on Alexa. It needs the Alexa Devices plugin (version 2.1 or newer, 2.2 to pick an Echo) on the same eisy. **alexa_device** is the Echo's number or name; empty means all.
- **alert_groups** sends one person's alerts to a different UD Mobile group, for example `Emma=Parents` sends everything about Emma to the group called Parents. This is how a caregiver or the other parent is told about a missed dose.
- **alert_message** and **alexa_message** change the wording (use `{{what}}` for the alert text).
- **Alert on plugin problem to UD Mobile** and **... to Alexa** (yes) report the messages shown at the top of this page.
- **Send Test Alert** on the controller tests them. **Restart Plugin** restarts this plugin.

### People, and how to add more
The first rows on the Configuration page are **number_of_people_refresh_after_save** and the alert rows. Then comes each person's group of rows: **person1_name**, **person1_birthday** and the rows for that person's medicines, health card and doctors. Type a name in **person1_name** and, if you like, a birthday in **person1_birthday** (`3/14/2015`, `March 14, 2015` and `2015-03-14` all work). Press **Save Changes**. Each person gets their own nodes.

**To add more people** (up to 8 in this edition):
1. Open the plugin's **Configuration** page. At the top, type the total number of people, for example `3`, in **number_of_people_refresh_after_save**.
2. Press **Save Changes**, then **reload the page** (refresh the browser). A full set of rows appears for each person: **person2_name** with its own rows, then **person3_name** and so on, in order, each person's rows together.
3. Type each new person's name (and birthday) and press **Save Changes**. Their nodes appear within a minute.

**To take people off:** type a smaller number (from `3` back to `2`) and Save. The rows for the extra person disappear from the page and their nodes are removed. What you typed for them is kept inside the plugin, so if you raise the number again their rows come back exactly as you left them. To remove a person for good, clear their name before lowering the number.

If the number is left blank, the page shows the people you have named (or just person 1). If a row you need is not on the page, press **Add Custom Parameter**, type its name exactly as written here (for example `person2_med3_name`) and Save. Use first names or short nicknames, each different from the others.

### Medicines
Up to 12 medicines per person. Each medicine has up to ten rows, shown with the person and medicine number (for example **person1_med1_name** is person 1, medicine 1). Add rows with **person1_med2_...** up to **person1_med12_...**:

| Row | What to type | Example |
|---|---|---|
| **person1_med1_name** | The medicine's name | `Vitamin D` |
| **person1_med1_dose** | How much each time. A number at the start is how many pills each dose uses. | `1 pill`, `2 puffs`, `1` |
| **person1_med1_times** | **Times a day** as a number (1 = 8 am, 2 = 8 am and 8 pm, 3 = 8 am, 2 pm and 8 pm, up to 8), or the exact clock times, or leave blank / type `as needed` | `2`, `8am 2pm 8pm`, `as needed` |
| **person1_med1_length** | How long to take it, for a temporary medicine such as an antibiotic: days, weeks or months. **Leave blank for a long term medicine** (or for as needed). | `7 days`, `2 weeks`, `10` |
| **person1_med1_pills** | How many pills are in the bottle now. Optional: leave blank and the plugin does not count pills or remind you to refill. | `90` |
| **person1_med1_hours_apart** | Optional, for **as needed** medicines only. The least number of **hours between doses**, so you do not take the next one too soon. Empty means 4 hours. The node says `wait 2.5 more hours` until it is safe. | `6` |
| **person1_med1_max_per_day** | Optional. The **most pills you may take in one day**. It also sets how many times **Dose Taken** is accepted in a day: the plugin refuses the next press once the limit is reached and shows `daily maximum reached`. For an as-needed medicine it replaces the usual 4 a day. | `8` |
| **person1_med1_refill_days** | Optional. Warn me this many days before **this** medicine runs out. Empty uses **refill_reminder_days** (the setting for all medicines). | `7` |
| **person1_med1_for** | Optional. What it is for. Shown on the medicine node and the summary sheet. | `blood pressure` |
| **person1_med1_doctor** | Optional. Who prescribed it. | `Dr Lee` |
| **person1_med1_pharmacy** | Optional. The pharmacy's name or phone number, so you know who to call for a refill. | `Corner Drug 555-0100` |
| **person1_med1_notes** | Optional. Anything to remember, such as how to take it. | `with food` |

The medicine node shows **Pills Left** (in the bottle) and **Pills Taken Today** (the pills you have taken so far today) and **Pills To Take Today** (how many are still to take today: the doses that are left today times the pills in a dose, or what is left under the daily maximum), what it is for, the notes, who prescribed it and the pharmacy, so you see them at a glance in the node list and in UD Mobile.

- **Long term** (length blank): reminders every day, with a refill reminder about **refill_reminder_days** (default 15) days before the pills run out.
- **Temporary course** (length filled in): it counts the doses, tells you if you are behind and finishes by itself.
- **As needed** (times blank or `as needed`): no dose times. It keeps a minimum gap and a daily limit so you do not double up: type `as needed 4h, 6` in the times row for at least 4 hours apart and at most 6 a day (the default is 4 hours and 4 a day).
- Clock times can be written 8am, 2:30pm or 20:00. Typing a number of times a day spreads them between 8 am and 8 pm; if you want other times, type the clock times.

At each dose time the medicine node shows **Dose Due** and you are alerted; if it is still not taken after **missed_after_minutes** (default 120) it shows **Missed Dose**. Press **Dose Taken** and the pill count goes down. **Skip Dose** logs a skip. **Refilled** puts the pill count back to the number in the pills row.

Doses, skips and refills are kept on this eisy only.

### Health card
Five rows per person: **person1_conditions**, **person1_allergies**, **person1_surgeries**, **person1_blood_type** (for example `O Positive`, with the letter O) and **person1_height** (for example `5 ft 10 in` or `178 cm`). Put several items in one row with commas, for example `Asthma, diabetes` in conditions, `Penicillin, peanuts` in allergies, `Appendix removed 2025, tonsils 2019` in surgeries and `O+` in blood type. Leave any row empty. They show on the person's Health Card node and on the summary sheet.

Readings: on the Health Card node use **Blood Pressure Top Number** then **Bottom Number**, **Blood Sugar** or **Weight**. The last readings are kept for the summary sheet. To get an alert when a reading is out of range, fill in **bp_limit** (for example `140/90`: alerts at or above either number) and **sugar_range** (for example `70-180`). Use the numbers your own doctor gave you. If they are empty, there are no range alerts.

### Logging weight, height, blood pressure and blood sugar on the fly
Weight, height, blood pressure and blood sugar are not settings rows. You log them when you take them, with buttons on the person's **Health Card** node (the node named like **Emma Health Card**). There is nothing to open in Configuration and nothing to save.

**On the eisy screen or in UD Mobile**
1. Open the node list and find **Emma Health Card** (the person's name, then Health Card).
2. Open it and choose the command (button) you want from the list.
3. A box asks for the number. Type it and press **Apply** (or **Run**).
4. Within a few seconds the number shows on the node and goes into the list of recent readings.

**Which button, and what to type**
- **Weight (lb):** the weight in pounds, for example `172` (decimals are fine, `172.5`).
- **Height (in):** the height in **inches**, for example `70` for 5 ft 10 in. The node and the summary sheet show it as `5 ft 10 in`. The newest height you log replaces the one in the **person1_height** settings row.
- **Blood Pressure Top Number**, then **Blood Pressure Bottom Number**: press the top number first (for example `128`), then the bottom number (`82`). The pair is saved when you give the bottom number.
- **Blood Sugar:** the reading, for example `105`.

**From a program, a scene, a button or an Alexa routine:** use Send Command on the Health Card node with the same command name and the number as its value, for example to log a weight from a smart scale's program.

**What is kept:** the latest of each shows on the Health Card node. The plugin keeps the last 30 readings, each with its date, in its own folder on your eisy, and the **Send Summary To Phone** and **Build Summary Sheet** buttons put the last 5 on the sheet under Recent readings. Nothing leaves the eisy unless you press one of those buttons or turn on alerts.

**Typing the height once instead:** if you do not want a button, type the height in the **person1_height** row (for example `5 ft 10 in` or `178 cm`) and Save.

### Doctors, checkups and reminder dates
Up to 6 doctors (or dentists, eye doctors, specialists) per person. Each doctor has eleven rows, shown with the person and doctor number (for example **person1_doctor1_name** is person 1, doctor 1). Add rows up to **person1_doctor6_...**:

| Row | What to type | Example |
|---|---|---|
| **person1_doctor1_name** | The doctor's name. This row is the one that creates the doctor, so fill it in first. | `Dr Lee` |
| **person1_doctor1_phone** | Phone number, shown on the node and the summary sheet | `555-1212` |
| **person1_doctor1_kind** | What kind of doctor | `dentist`, `eye doctor`, `family doctor` |
| **person1_doctor1_last** | **Your last visit** | `June 5, 2026` or `6/5/2026` |
| **person1_doctor1_next** | **Your next appointment**, with a time if you like | `January 15, 2027 9:30 am` or `1/15/2027` |
| **person1_doctor1_every** | How often you go, so the plugin works out the next checkup for you: days, weeks, months or years (a plain number means months) | `6 months`, `1 year`, `12 weeks` |
| **person1_doctor1_remind** | **Remind me this many days before** the visit. Empty means the day before and the day of. | `7`, `14`, `1 week`, `2 weeks` |
| **person1_doctor1_questions** | **Questions to ask** at the visit. Included in the reminder alert and on the summary sheet | `Ask about the new pills` |
| **person1_doctor1_bring** | **What to bring or do**, for the evening-before prep alert | `Insurance card, fast 8 hours` |
| **person1_doctor1_referral** | Referral or prior authorization status: **needed**, **requested** or **approved** | `requested` |
| **person1_doctor1_referral_expires** | The day the referral or authorization runs out | `March 1, 2027` |

How the dates work:
- **Last visit** is where you record when you were last there. Press **Visit Done** on the doctor's node after a visit and today's date becomes the last visit for you. If you also type a date in the last visit row and it is later, your typed date is used.
- **Next appointment** is a booked visit. It counts until the date has passed and a visit is recorded; after that the plugin goes back to working out the next checkup.
- **Every** with a last visit makes the next checkup for you: last visit **June 5, 2026** and every **6 months** means the checkup is due **December 5, 2026**. With nothing booked, the node shows **checkup due** with that date, and shows **Overdue** and alerts you once if the date passes with no visit.
- **Remind** sets how many days ahead you are alerted (an alert when the visit comes inside that many days, again the day before and again on the day). Appointment reminders say to bring the medication list.

**Questions to ask.** Type them in **person1_doctor1_questions**. They are shown on the doctor's node (**Questions To Ask**), added to the appointment reminder alert (the coming-up, tomorrow and today alerts) and printed on the summary sheet.

**Appointment prep alert.** Type what to bring or do in **person1_doctor1_bring** (for example `Insurance card, fast 8 hours`). The evening before a booked appointment, at the time in **prep_alert_time** (for example `6pm`; empty means 6 pm), you get one alert: "tomorrow at 9:30 am with Dr Lee. Bring: insurance card, fast 8 hours." with your questions. It stays up on the node (**Appointment Prep**) until the appointment is over. With nothing in the bring row there is no prep alert. Only a booked appointment (the next row) gets one, not a checkup the plugin worked out.

**Referrals and prior authorization.** Set **person1_doctor1_referral** to **needed**, **requested** or **approved**, and **person1_doctor1_referral_expires** to the day it runs out. The node shows the **Referral** status and **Referral Good Until**. You are alerted when the expiry is within **referral_warning_days** days (empty means 14), when it has expired, and when a referral is still needed or requested within 7 days of a booked appointment. The referral status of a doctor with no referral rows stays **None**.

The node shows the status (**No Appointment**, **Later**, **Due Soon**, **Tomorrow**, **Today**, **Passed**, **Overdue**), the days until the visit, the date, the last visit, the kind of doctor and the phone number. The older one-line form still works: `person1_doctor1` = `Dr Lee | 555-1212 | 1/15/2027 9:30 am`.

### Pharmacy, insurance and emergency contact
Each person has a **Care Info** node (named like **Emma Care Info**) that appears when you fill in any of these rows. They are also printed on the summary sheet and included in **Send Summary To Phone**:

| Row | What to type | Example |
|---|---|---|
| **person1_pharmacy_name** | The pharmacy's name | `Corner Drug` |
| **person1_pharmacy_phone** | The pharmacy's phone number | `555-0100` |
| **person1_insurance_company** | The insurance company | `Acme Health` |
| **person1_member_id** | The member ID on the card | `X123456` |
| **person1_group_number** | The group number on the card | `G77` |
| **person1_emergency_name** | Who to call in an emergency | `Pat` |
| **person1_emergency_phone** | Their phone number | `555-0199` |

These stay on your eisy like everything else, and appear in the node list, so anyone who can open your eisy can read them. Leave out anything you do not want shown.

### Vaccines and checkup reminders (flu shot, dentist, eye exam)
For vaccines and things you do on a schedule that are not a visit with one doctor: a yearly flu shot, a tetanus booster every 10 years, the dentist every 6 months, an eye exam every 2 years. Each person starts with three sets of rows (add more by typing rows up to **person1_vaccine6_...**):

| Row | What to type | Example |
|---|---|---|
| **person1_vaccine1_name** | What it is. This row creates the reminder node | `Flu shot`, `Tetanus booster`, `Dentist`, `Eye exam` |
| **person1_vaccine1_last** | When you last had it | `October 5, 2026` |
| **person1_vaccine1_every** | How often: days, weeks, months or years (a plain number means months) | `1 year`, `6 months`, `2 years` |
| **person1_vaccine1_remind** | Remind me this many days before it is due. Empty means 14 days | `30`, `2 weeks` |

Each one gets a node named like **Emma Flu shot** showing **Due Soon**, **Tomorrow**, **Today** or **Overdue**, the date it is due and when you last had it. Press **Done Today** on the node when you have had it: today becomes the last date and the next one is worked out for you. **Undo Done Today** takes that back.

### Buttons (commands)
Open a node in your node list and press a button. You can also run any button from a program, a scene, UD Mobile or an Alexa routine.

| Node | Button | What it does |
|---|---|---|
| Controller | Update Now | Reads your settings again right away |
| Controller | Restart Plugin | Restarts this plugin (it comes back in about 30 seconds) |
| Controller | Send Test Alert | Sends a test message to UD Mobile and Alexa, if turned on |
| Person | Build Summary Sheet | Builds the one-page summary for a doctor (see below) |
| Person | Send Summary To Phone | Pushes that summary to UD Mobile right now |
| Medicine | Dose Taken | Counts the dose and takes the pills off the count |
| Medicine | Skip Dose | Marks this dose as skipped (no pills taken off) |
| Medicine | Refilled | Puts the pill count back to the number in the pills row |
| Medicine | Override Wait | Lets the **next** Dose Taken through even if the wait between doses or the daily maximum would refuse it. Use it only when you have been told it is fine, for example by your doctor or pharmacist |
| Medicine | Reset Today | Resets **everything done today** on this medicine in case something went wrong: taken and skipped doses are cleared, the pills come back to the count and the wait is removed. It cannot be undone, and it asks no question first, so press it carefully |
| Health Card | Blood Pressure Top Number | Logs the top (systolic) number |
| Health Card | Blood Pressure Bottom Number | Logs the bottom (diastolic) number; press it right after the top number |
| Health Card | Blood Sugar | Logs a blood sugar reading |
| Health Card | Weight (lb) | Logs the weight in pounds |
| Health Card | Height (in) | Logs the height in inches (70 shows as 5 ft 10 in) |
| Doctor | Visit Done | Records that you went today: it becomes the last visit, and the next checkup is worked out from it |
| Doctor | Undo Visit Done | Takes back a Visit Done press: the dates you typed in the settings count again |
| Reminder | Done Today | Records that you had the vaccine or checkup today, and works out the next one |
| Reminder | Undo Done Today | Takes back a Done Today press |

For the buttons that take a number (blood pressure, blood sugar, weight): choose the button, type the number in the box that appears, and press Apply. Blood pressure takes two presses: the top number first, then the bottom number.

### Summary sheet for a doctor
Press **Build Summary Sheet** on a person's node. It builds one short page for that person from what you entered in this plugin, whichever of these it has: conditions, allergies, surgeries, height, pharmacy, insurance, emergency contact, medicines, recent readings, doctors (with referral, what to bring and questions to ask), and vaccines and checkups. It appears as a message at the top of this plugin's page, is kept in the plugin's own folder, and is sent to UD Mobile when phone alerts are on. Nothing else leaves your eisy.

Press **Send Summary To Phone** to push the same summary to UD Mobile right now, laid out in short sections (conditions, pharmacy and insurance, medicines, readings, doctors, vaccines and checkups) so you can hold it up at the appointment. It goes to the person's alert group (see **alert_groups**) or to your default phones, and it sends even when phone alerts are off, because you pressed the button. A long summary arrives as two or three messages.

### Example setup
For a family of two, in the plugin's Configuration:

| Row | Value |
|---|---|
| person1_name | `Emma` |
| person1_birthday | `March 14, 2015` |
| person1_med1_name | `Vitamin D` |
| person1_med1_dose | `1 pill` |
| person1_med1_times | `1` |
| person1_med1_pills | `90` |
| person1_med1_for | `bones` |
| person1_med1_notes | `with food` |
| person1_med2_name | `Antibiotic` |
| person1_med2_dose | `1 pill` |
| person1_med2_times | `3` |
| person1_med2_length | `7 days` |
| person1_med2_pills | `21` |
| person1_conditions | `Asthma, eczema` |
| person1_allergies | `Penicillin, peanuts` |
| person1_surgeries | `Tonsils removed 2019` |
| person1_blood_type | `O Positive` |
| person1_height | `5 ft 10 in` |
| bp_limit | `140/90` (use your doctor's numbers) |
| person1_doctor1_name | `Dr Kim` |
| person1_doctor1_kind | `dentist` |
| person1_doctor1_last | `June 5, 2026` |
| person1_doctor1_every | `6 months` |
| person1_doctor1_remind | `14` |
| person1_doctor1_bring | `Insurance card` |
| person1_pharmacy_name | `Corner Drug` |
| person1_vaccine1_name | `Flu shot` (with last `October 5, 2026` and every `1 year`) |
| number_of_people_refresh_after_save | `2` (then Save and reload the page; the rows for person 2 appear) |
| person2_name | `Tom` (with the same kind of rows as person 1) |
| phone_alerts | `yes` |

Press **Save Changes**, wait a minute, then press **Send Test Alert**.

### Troubleshooting
- **I pressed a button by mistake.** Every button can be taken back:
  - **Dose Taken, Skip Dose, Override Wait:** press **Reset Today** on that medicine. It resets everything done today on it (doses, skips, the wait), and gives the pills back. **Refilled:** type the right pill count in the pills row and Save.
  - **Visit Done:** press **Undo Visit Done** on the doctor, or retype the last visit row (for example `November 1, 2026` instead of `11/1/2026`) and Save: what you typed wins.
  - **Done Today** on a vaccine or checkup reminder: press **Undo Done Today**.
  - **A wrong weight, height, blood pressure or blood sugar:** press the same button again with the right number. The newest number is the one shown, and the list of recent readings keeps both, so the sheet shows the mistake as an earlier reading.
  - **Send Test Alert, Send Summary To Phone, Build Summary Sheet, Update Now:** these only send or refresh. They change nothing to undo.
  - **Restart Plugin:** restarts the plugin. Your settings and history stay.
- **Nothing appears after Save.** Wait a minute and refresh the page. Check that **person1_name** has a name and that there is no typo in the row names (they must match this guide exactly). A date, time or number the plugin cannot read is reported as a message at the top of the plugin's page.
- **The rows for another person are not on the page.** Type the number of people in **number_of_people_refresh_after_save**, press **Save Changes** and reload the page (refresh the browser).
- **A person or medicine is missing.** The limit is 8 people, 12 medicines, 6 doctors and 6 vaccine or checkup reminders per person. Anything beyond is ignored.
- **A time is wrong.** Typing a number in **times** (for example `3`) spreads the doses between 8 am and 8 pm. If you want other times type the clock times, such as `7am 1pm 9pm`.
- **I did not get a reminder.** Check **phone_alerts** is `yes`, press **Send Test Alert**, and check UD Mobile's notification settings. For Alexa, check the Alexa Devices plugin is running.
- **I pressed Dose Taken by mistake.** Press **Refilled** to reset the pill count to the number in the pills row, or change the pills row and Save.
- **I want to start over.** Clear a person's name and Save to remove that person and their nodes; the plugin keeps only a short history (35 days) in its own folder.
- **Reminders stopped after a restart.** They resume on their own within a minute of the plugin starting.
- **Who can see my health information?** Only you, on your eisy. Nothing is sent to the internet. Alerts and summaries go only to your own UD Mobile or Alexa when you turn them on or press the button.

### Important: information only, please read
Health Hub is a personal reminder and note-keeping tool. It is for information only.

- **We are not doctors, pharmacists or a medical service.** Nothing in Health Hub, its screens, messages, alerts or summary sheets is medical advice, a diagnosis or a treatment. It never works out a dose and never checks medicines against each other. Always follow your doctor's and pharmacist's instructions and ask them if you are unsure.
- **Not for emergencies.** In an emergency call your local emergency number (911 in the US). Do not wait for a reminder or an alert.
- **Do not rely on it alone.** Reminders and alerts can be late or fail: power or internet outages, the phone or Alexa being off, a plugin restart, a bug. Keep your usual way of making sure medicines are taken, refilled and appointments kept.
- **You are responsible for what you enter and what you leave out.** The plugin shows only what you typed in. If a medicine, allergy, condition, dose, time, phone number or appointment is missing, wrong or out of date, that is on you. Check the summary sheet against your doctor's and pharmacist's records before you show it to anyone.
- **Your health information stays on your own eisy.** Summaries leave it only when you press a button or turn on alerts, and then they go to your own UD Mobile or Alexa. You decide who sees them.
- **No warranty, no liability.** Health Hub is provided as is, with no promise that it is accurate, complete, on time or fit for any purpose. To the fullest extent the law allows, the author is not liable for any loss, injury or harm from using it or from relying on it. Use it at your own risk. Ranges and limits you type in are your own: use the numbers your doctor gave you.

### Privacy and safety
Everything is stored on your eisy. There is no cloud and no account. Names, medicines and conditions are never written to the log. Alerts go to UD Mobile and Alexa only if you turn them on, and they name the person and the medicine, so use **alert_group** if others can see your phone.
