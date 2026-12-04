### 2.4.0: December 4th, 2026
* Feature: the booking token is now sent to Aquos when the contact is created, so Aquos (and HubSpot, through the Aquos connection) can build the cancellation link

### 2.3.1: November 16th, 2026
* Calendar: the day labels of the week list (e.g. "LUN 16") and the month labels are bigger and easier to read; the month is now shown in blue with a capital first letter
* Fix: the selected day was unreadable (blue text on blue background) when it was also today's date

### 2.3.0: November 2nd, 2026
* Feature: when the booking form is validated, a time slot that is no longer available (filled in the meantime, or not offered by the calendar) is refused by the server with the same rules as the calendar, for every user role
* The error is shown in a visible box with a clear message, replacing the generic Gravity Forms title when the time slot is the only invalid field
* Fix: the calendar sent the same week request twice on its first display, it is now sent once
* Fix: the French translation of the time slot message was missing from the compiled `.mo` file, which is rebuilt
* Remove a debug `console.log` from `renderCalendar`
* Add PHPUnit tests (time slot availability and validation) and Playwright tests (validation of the time slot on submit)

### 2.2.0: October 30th, 2026
* Performance: the booking calendar now loads the 7 days of a week with a single AJAX request (`tmsm-aquatonic-course-booking-times-week`) instead of 7
* Performance: participants already booked are counted with one SQL query per day instead of one query per time slot (291 queries down to 7 for a week)
* Performance: slots of a week are kept 60 seconds in the browser, so picking another day of the same week no longer sends any request; an outdated request is cancelled when the week or the number of participants changes
* Fix: the public class constructor no longer computes all the time slots (and discards them) on every WordPress request
* The `tmsm-aquatonic-course-booking-times` action is kept unchanged for pages still serving the previous script
* Add PHPUnit tests (`tests/php`) and Playwright tests (`tests/e2e`) proving the slots are identical to the previous implementation

### 2.1.9: May 09th, 2026
* Fix multi-page GravityForms detection: hidden-page check now walks up to the closest `gform_page_X_Y` container and reads its `display` style, instead of relying on `:visible` on the calendar container (which could give false positives depending on parent visibility)
* Add `overflow: hidden` fallback before `overflow: clip` on the calendar wrapper for browsers that don't support `clip`

### 2.1.8: May 08th, 2026
* Fix booking form submission on multi-page GravityForms: calendar JS now exits early on page 2+ (container not visible), preventing `clearSelection()` from wiping the date/time values persisted by GF between pages
* Fix time slot AJAX loading: switched from `$.post()` to `$.ajax({ dataType: 'json' })` so the JSON response is parsed correctly
* Fix date and time GF fields not submitted: disabled inputs are enabled with `.prop('disabled', false)` before being filled, so the browser includes them in the POST
* Fix PHP fatal error when `DateTime::createFromFormat` returns false for `$course_start`: `modify()` is now called only if the object is valid

### 2.1.7: May 07th, 2026
* Fix calendar scroll positioning on all devices (iOS, Android, laptop) — use `requestAnimationFrame` to wait for layout reflow before computing scroll target, preventing the calendar from drifting out of position
* Replace `$('html, body').animate()` with native `window.scrollTo({ behavior: 'smooth' })` to avoid the known iOS Safari / cross-browser scroll conflict
* Replace `overflow: hidden` with `overflow: clip` on the calendar wrapper to prevent stacking-context side effects during scroll

### 2.1.6: May 06th, 2026
* Fix calendar overload on reservations parcours 

### 2.1.5: May 06th, 2026
* Fix calendar for reservations parcours

### 2.1.4: May 06th, 2026
* Fix calendar for the old navigator add compatibility
* Refactor javascript file for performances and readability

### 2.1.3: May 1st, 2026
* Add aquos_send_contact, aquos_update_status, and new helpers
* Clean logs to avoid personnal datas to be seen (PII)

### 2.1.2: March 6th, 2026

* Update calendar with message instead of choice if no hour slot or closed
* Delete text in calendar header  

### 2.1.1: March 6th, 2026

* Fix form validations.
  
### 2.1.0: March 5th, 2026

* Add new datepicker for reservations.

### 2.0.12: March 3rd, 2026

* Add reservations export button for aquatonic course booking

### 2.0.11: April 15th, 2025
* Add email field in the reservation board

### 2.0.10: April 15th, 2025
* Fix DI incrementation for aquatonic parcours

### 2.0.9: November 27th, 2024
* Add stats dashboard for course bookings over the years.

### 2.0.8: November 14th, 2024
* change the if condition to check if it is a test or production mode, for the Dashboard

### 2.0.7: January 29th, 2024
* Customize pdf file with name and firstname fields
  
### 2.0.6: November 30th, 2022
* Customize email with "To" header set to firstname lastname <email>

### 2.0.5: November 24th, 2022
* Minify CSS file
* Loading icon with Font Awesome instead of Glyphicon
* New setting: Dialog Insight "Bookings Number" Field
* Increment "Bookings Number" on arrival

### 2.0.4: April 6th, 2022
* Send to Aquos only bookings "self", exclude for "other"
* Display "self" info in bookings list

### 2.0.3: March 9th, 2022
* Fix debug

### 2.0.2: March 8th, 2022
* Customer Alliance: check customers 2 hours after their course, instead of  1 day after

### 2.0.1: March 4th, 2022
* Customer Alliance: submit arrived customers with "Guest" API

### 2.0.0: February 22nd, 2022
* Fix - Minidashboard "can start" was missing

### 1.9.9: February 10th, 2022
* Fix - Compatibility with new attendance camera names

### 1.9.8: February 9th, 2022
* Download PDF: disable button after click

### 1.9.7: February 9th, 2022
* Download PDF: renamed filename
* Download PDF: removed unused code

### 1.9.6: February 9th, 2022
* Download PDF: prevent multiple clicks on button and text button changing when downloading

### 1.9.5: January 24th, 2022
* Booking Form: animate to weekday times after filling a number of participants
* Google Pay Passes: fix error while  creating pass with organizations names with apostrophe 

### 1.9.4: January 11th, 2022
* Shortcode: [tmsm_aquatonic_course_booking_remainingdays_left] displays remaining days to book or the date when booking will be available at a later date.

### 1.9.3: December 8th, 2021
* History: quick fix for history table only listing 200 items
* History: allow to filter by begin/end dates
* History: save results as Excel

### 1.9.2: December 6th, 2021
* History: weekend in blog, display day name
* Booking Form: new field "for" (self, other) that disables Dialog Insight integration (no contact added, no booking added)
* Tweak: forms need to be updated with this field and logic conditions (class name: tmsm-aquatonic-course-for)
* Database version 6 

### 1.9.1: November 18th, 2021
* Update translations
* Fix update contacts by ID
* New feature: save dashboard past history, see logs in the "History" tab

### 1.9.0: November 16th, 2021
* Google Pay Pass: don't display errors on frontend
* Google Pay Pass: fix logo path

### 1.8.9: November 15th, 2021
* Google Pay Pass: check config before generating pass
* Google Pay Pass: check account file before generating pass
* Fix Lessons data with time starting not at multiple of 15 minutes (5, 10, 20, 25 ...)

### 1.8.8: November 15th, 2021
* Tweak stat: participants by date can be found in the past
* Download PDF of booking: add {booking_download_link} to confirmations
* Booking Confirmation: Google Pay Passes
* Dialog Insight: flag beneficiary field for contact when booking arrived

### 1.8.7: November 2nd, 2021
* Booking Form: validate postal code field (only digits and 5 characters)
* Booking Form: validate city field (cannot have digits)

### 1.8.6: October 29th, 2021
* Reorder stats (tables at the top)
* Check bookings data fields length before submitting
* Booking Form: Allow admins to not fill email field

### 1.8.5: October 21st, 2021
* Admins can book at a later date

### 1.8.4: October 20th, 2021
* Update DB version

### 1.8.3: October 20th, 2021
* Update graph colors
* New stat: total participants by status
* Booking Form: new fields postalcode and city (need to add the fields to the GF forms also)

### 1.8.2: October 11th, 2021
* New stat: Past Bookings by date and by type
* New stat: Future Bookings by date
* Fix allow admin up to 10 participants (equal to 10)

### 1.8.1: September 24th, 2021
* API: Better error messages for Dialog Insight API
* Booking Form: Hide Date and Times fields with CSS, need to make visible the fields in Gravity Forms field setup
* Booking Form: Show summary for hint

### 1.8.0: September 13th, 2021
* Fix allow admin up to 10 participants

### 1.7.9: September 13th, 2021
* Fix minidashboard missing values

### 1.7.8: September 10th, 2021
* Booking Form: Allow admins to book for up to 10 participants

### 1.7.7: September 7th, 2021
* Bookings List: Fix cancel button in admin did not open the confirm prompt
* Dashboard: Alternative 1 calculation now default
* Dashboard: Free values can't be above capacity nor below 0

### 1.7.6: July 15th, 2021
* Alternative calculation of free place

### 1.7.5: July 13th, 2021
* Booking Form: Inverse the 2 steps how to: reorder fields, conditional logic (participants not empty) on continue button, remove conditional logic on submit button
* Lessons: consider more time in the course, with two news settings, lessonbefore and lessonafter
* Booking Form: Mask on phone number field allowing +33123456789 0123456789
* Bookings List: Sort by fullname, fix sorting by date
* Removed date/phone masks, now done with Frontend Optimizations 1.3.8

### 1.7.4: July 8th, 2021
* Booking form validation refactoring
* Gravity Forms 2.5 compatibility: remove condition on submit button, update frontend optimizations

### 1.7.3: July 8th, 2021
* Bookings list: Lastname in uppercase
* Mark as arrived: display number of participants
* Booking form validation: better validation of year of birth

### 1.7.2: July 8th, 2021
* New stat: customers with most no-shows
* Bookings list: click on customer name to display list of all bookings

### 1.7.1: July 7th, 2021
* Store Aquos error in booking entry as _aquos_status
* Bookings list now with phone number and barcode, but displayed on mouseover the full name
* Bookings list now lists active and noshow bookings by default
* Bookings list can be sorted by date_created
* New setting page: stats, with booking status percentage

### 1.7.0: July 6th, 2021
* Refactoring of dashboard calculation, now calculated with cron event

### 1.6.4: July 2nd, 2021
* Optimization preventing passing many days pages too fast (possibly causing serveur load)

### 1.6.3: June 30th, 2021
* Optimized forms CSS
* Fixed status labels when WooCommerce is not enabled
* Fix cancel form without explaination 
* Filter bookings by arrived status
* Better UX
* Display "Closed" when allotment is null
* New loading icon
* "If you can't see the barcode" URL now redirects to cancel page

### 1.6.2: June 22th, 2021
* Optimized email CSS
* Booking confirmation email now has a link to access barcode
* New cancel booking page, with barcode

### 1.6.1: June 22th, 2021
* Remove error logs
* Fix bookings query with prepare, that prevented case insensitive searches
* Prevent URL too long in bookings list search
* Display success message after changing booking status

### 1.6.0: June 17th, 2021
* Remove special chars from tokens
* Aquos contact feedback with name and booking date
* Due to problem with Aquos webservice, the contacts are now sent with a cron every 5 minutes, and not through the gravity form submission

### 1.5.0: June 15th, 2021
* Fix filter bookings query
* Adding debug information
* Better bookings search allowing to search only by name
* Removed jquery mask for birthdate
* Better handling of birthdate (need to create another GF field, and update StormBringer theme)
* Confirm prompt for cancellation button

### 1.4.9: June 14th, 2021
* Removed link to dashboard from minidashboard

### 1.4.8: June 1st, 2021
* Remove debug log
* Updated translations
* Removed dangerous queries
* Bookings list in backend: Cancel button 

### 1.4.7: June 1st, 2021
* Treatments allotment

### 1.4.6: June 1st, 2021
* Remove debug
* Updated translations
* Fix realtime value when negative
* Better view of bookings, with filters: name, course date, creation date

### 1.4.5: May 31th, 2021
* Automatic refresh of data now executed one minute after cron event has executed, to let time to do the actions
* Mini dashboard: Remove javascript, fix margins, add link to main dashboard
* Fix missing aquos_generate_signature function
* Prevent non-admins from seeing dashboard calculations
* New setting: Blocked before date
* Allow 0 for text settings

### 1.4.4: May 27th, 2021
* Dialog Insight: Make birthdate value optional when sending to web service
* Markup "modifyUrl" now goes to cancel page, not contact page
* Require wp-i18n for using sprintf in javascript
* "Pick a timeslot" before the timeslots in the select menu
* Format phone for Dialog Insight
* Fix title info was not submitted to Dialog Insight web service
* Fix capability "aquatonic_course" for shop_manager
* Fix dropdown menu buttons margins
* Fix dashboard now values now only use capacity and realtime, not bookings
* Settings page now restricted to administrators 
* Fix timeslots, remove the first option "Pick a timeslot" to let appear first "No timeslot available"
* Send contact info to Aquos when submitting booking (not when status=arrived anymore)
* Mini dashboard

### 1.4.3: May 24th, 2021
* Times dropdown must be above header in fixed position 
* Admin: Better label on change booking status button
* Front: Only load times when on step 2
* Fix no distraction mode after Elementor footer update
* Enqueue min JS file for production
* New form field in add form: summary to display selected summary of the booking before confirming
* Smooth transition to summary field after selecting time

### 1.4.2: May 19th, 2021
* No Distraction for StormBringer theme
* Fix $el.content for WordPress 5.7
* Allow shop_manager role to access the admin pages
* Remove update bookings query for testing (too dangerous for production)

### 1.4.1: May 04th, 2021
* New fields for testing: Real Time Attendance, Lessons Date
* Calculate dashboard with lessons members
* Rename capacity for allotment
* New dashboard colors for allotment

### 1.4.0: April 14th, 2021
* Gravity Forms: Add WooCommerce styling to message content
* Gravity Forms: Customize email notification (headers, message, to, subject) to use WooCommerce CSS styling
* New GF merge tag for barcode block
* Add custom CSS to emails for dark mode
* New setting: Dialog Insight Source Code
* New settings: Aquos endpoints and site ID
* Aquos: send contact information with web service request (with signature)
* New booking field: title (Miss or Mr)
* New database version number: 3

### 1.3.0: April 13th, 2021
* Gravity Forms: Use WooCommerce email templates for notifications
* Barcode logo round and white
* Email markup for EventReservation (Barcode needs testing)
* New settings for add booking and cancel booking pages
* Barcode logo for Aquatonic
* New hook for adding GF entry into custom database: gf_entry_saved instead of gform_after_submission
* Barcode white border (with background-image)

### 1.2.0: April 7th, 2021
* Add vendor php-barcode-generator
* Action to generate a barcode image from a barcode number
* Gravity Forms merge tag for barcode image action URL
* Gravity Forms merge tag for barcode number

### 1.1.2: April 6th, 2021
* Fix fill booking_id when changing status
* Fix sending JSON data with default function, not error or success  
* Remove Gravity Forms overflow hidden
* better Dialog Insight settings control

### 1.1.1: April 5th, 2021
* Add barcode field to course sql table
* Barcode scan JSOn returns error messages

### 1.1.0: March 9th, 2021
* Dialog Insight API refactoring
* Dialog Insight: mark booking as arrived
* Attendance counter: include jQuery Countdown library
* Attendance counter: minutes until next refresh of the cron event
* Attendance counter: refresh button to force run of cron event
* Check Dialog Insight API connection on saving settings
* Check Gravity Forms settings (classes, input names, feeds) on saving

### 1.0.1: March 1st, 2021
* Encode token in URL
* Update forms CSS styling
* Update FR translation

### 1.0.0: February 26th, 2021
* First version