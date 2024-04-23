![RuffReminderSchema](https://github.com/Miketuazon/RuffReminder/assets/116211641/36f19abd-50f6-4002-8ede-e763c0c7f12b)

<hr>

## Users Table:
  * id integer [primary key]
  * username string
  * email string
  * password_hash string
  * first_name string
  * last_name string
  * phone_number string
  * profile_picture_url string
  * is_active boolean
  * is_admin boolean
  * created_at timestamp
  * updated_at timestamp

## Photos Table
  * id integer [primary key]
  * photo_name string
  * photo_details string
  * photo_location string
  * user_id integer, fKey to Users table
  * created_at timestamp

## Reminders Table 
  * id integer [primary key]
  * reminder_name string
  * reminder_description string
  * reminder_status enum [ note: 'active completed dismissed']
  * reminder_date date
  * reminder_time time
  * created_at timestamp
  * updated_at timestamp
  * user_id integer, fKey to Users table

## Activities Table 
  * id integer [primary key]
  * activity_name string
  * activity_type string
  * activity_duration integer
  * activity_notes string
  * activity_date datetime
  * user_id integer, fKey to Users table