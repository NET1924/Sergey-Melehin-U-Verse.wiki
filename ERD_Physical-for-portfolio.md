ERD Физическая модель проекта U-Verse

https://dbdiagram.io/

<img width="4765" height="3531" alt="ERD Физическая модель" src="https://github.com/user-attachments/assets/187a2417-4163-472e-bfc4-3c0006beaadc" />

**Исходный код**

````
Table role {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null]
  description text
  permissions varchar[256] [not null]
}

Table state {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null]
  description text
  code varchar[128] [not null, note: 'Код состояния: draft, moderation, approved, rejected, new, processing...']
  updated_at timestamptz
}

Table category {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null]
}

Table tariff {
  id uuid [primary key, not null, unique]
  title varchar[128] [not null]
  description text
  created_at timestamptz [not null]
}

Table notification_types {
  id uuid [primary key, not null, unique]
  name varchar[100] [not null]
  description varchar[64]
}

Table employee {
  id uuid [primary key, not null, unique]
  surname varchar[32] [not null]
  first_name varchar[32] [not null]
  middle_name varchar[32]
  role_id uuid [ref: > role.id, not null]
  phone varchar[16] [not null, unique]
  email_login varchar[128] [not null, unique]
  password varchar[256] [not null]
  is_active bool [not null, default: true]
  hired_at timestamptz
  terminated_at timestamptz
  position varchar[256] [not null]
  teacher_application_id uuid [ref: > teacher_application.id, note: 'Ссылка на заявку, по которой сотрудник был принят']
}

Table student {
  id uuid [primary key, not null, unique]
  last_name varchar[48] [not null]
  first_name varchar[48] [not null]
  middle_name varchar[48]
  phone varchar[16] [unique]
  phone_verified boolean [not null, default: false]
  phone_verified_at timestamptz
  email varchar[128] [not null, unique]
  email_verified boolean [not null, default: true]
  email_verified_at timestamptz
  birthday date [not null]
  password varchar[256] [not null]
  gender char[1] [note: 'M / F']
  is_active boolean [not null, default: true]
  city varchar[64]
  country varchar[64]
  language enum [default: "ru", note: 'Язык интерфейса: ru, en']
  about_me varchar[1000]
  avatar_url varchar[500]
  avatar_mime_type varchar[20] [note: 'image/jpeg или image/png']
  avatar_size int [note: 'Макс. 2097152 байт']
  is_loyalty boolean [not null, default: false]
  last_login_at timestamptz [not null]
  created_at timestamptz [not null, default: `now()`]
  updated_at timestamptz
  deleted_at timestamptz
}

Table verification_code {
  id uuid [primary key, not null, unique]
  student_id uuid [ref: > student.id, not null]
  type varchar[10] [not null, note: 'email / phone']
  code varchar[6] [not null]
  expires_at timestamptz [not null]
  is_verified boolean [not null, default: false]
  attempts int [not null, default: 0]
  created_at timestamptz [not null, default: `now()`]
}

Table course {
  id uuid [primary key, not null, unique]
  name varchar[60] [not null]
  description text [not null]
  duration int [not null, note: 'Длительность в часах']
  access_period int [not null, note: 'Период доступа в днях']
  created_at timestamptz [not null]
  updated_at timestamptz
  published_at timestamptz
  is_active boolean [not null, default: true]
  category_id uuid [ref: > category.id, not null]
  owner_id uuid [ref: > employee.id, not null]
  admin_id uuid [ref: > employee.id, not null]
  state_id uuid [ref: > state.id, not null]
}

Table course_tariff {
  id uuid [primary key, not null, unique]
  course_id uuid [ref: > course.id, not null]
  tariff_id uuid [ref: > tariff.id, not null]
  price numeric[9,2] [not null]
}

Table module {
  id uuid [primary key, not null, unique]
  name varchar[60] [not null]
  description text
  created_at timestamptz [not null]
  course_id uuid [ref: > course.id, not null]
  number int [not null, note: 'Порядковый номер модуля']
}

Table lesson {
  id uuid [primary key, not null, unique]
  title varchar[128] [not null]
  description text
  created_at timestamptz [not null]
  module_id uuid [ref: > module.id, not null]
  lesson_type varchar[16] [not null, note: 'video / webinar / text / test']
  lesson_date date
  lesson_time timestamptz[0]
  webinar_url text
  duration int [not null, note: 'Длительность в минутах']
}

Table homework {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null]
  description text [not null]
  homework_type varchar[50]
  deadline timestamptz [not null]
  state_id uuid [ref: > state.id, not null]
  created_at timestamptz [not null]
  modified_at timestamptz
  lesson_id uuid [ref: > lesson.id, not null]
  employee_id uuid [ref: > employee.id, not null]
}

Table file {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null]
  type_file varchar[32] [not null]
  file_storage_id varchar[50] [not null]
  mime_type varchar[64] [not null]
  lesson_id uuid [ref: > lesson.id]
  homework_id uuid [ref: > homework.id]
  teacher_application_id uuid [ref: > teacher_application.id, note: 'Дополнительные документы к заявке преподавателя']
  created_at timestamptz [not null]
  size int
}

Table student_course {
  id uuid [primary key, not null, unique]
  course_id uuid [ref: > course.id, not null]
  student_id uuid [ref: > student.id, not null]
  progress int [not null, default: 0]
  status varchar[20] [not null, default: 'active', note: 'active / completed / dropped']
  enrolled_at timestamptz [not null, default: `now()`]
  completed_at timestamptz
  certificate_id uuid [ref: <> certificate.id]
}

Table certificate {
  id uuid [primary key, not null, unique]
  student_id uuid [ref: > student.id, not null]
  course_id uuid [ref: > course.id, not null]
  certificate_number varchar[50] [not null, unique]
  issued_at timestamptz [not null, default: `now()`]
  pdf_url varchar[500]
  verification_url varchar[500]
}

Table application {
  id uuid [primary key, not null, unique]
  number varchar[50] [not null, unique]
  state_id uuid [ref: > state.id, not null]
  student_id uuid [ref: > student.id, not null]
  type varchar[128] [not null]
  created_at timestamptz [not null]
  promo_code varchar[20]
  discount_amount NUMERIC[12, 2] [not null]
  total_amount NUMERIC[12, 2] [not null]
  spent_points int [not null]
  return_requested_at timestamptz
  return_reason text
}

Table payment {
  id uuid [primary key, not null, unique]
  payment_number varchar[10] [not null]
  state_id uuid [ref: > state.id, not null]
  application_id uuid [ref: > application.id, not null]
  paid_at timestamptz
  payment_method varchar[20] [not null]
  transaction_id varchar[100] [not null, unique]
  document_url varchar[200] [not null]
  paid_amount numeric[9,2] [not null]
  amount numeric[12,2] [not null]
  receipt_id varchar[100] [unique]
  payment_type varchar[20] [not null]
  refund_amount numeric[12,2]
  refund_transaction_id varchar[100] [unique]
  refund_receipt_id varchar[100] [unique]
}

Table notification {
  id uuid [primary key, not null, unique]
  name varchar[100] [not null]
  template_text text [not null]
  notification_types_id uuid [ref: > notification_types.id, not null]
}

Table notification_settings {
  id uuid [primary key, not null, unique]
  student_id uuid [ref: > student.id, not null]
  notification_types_id uuid [ref: > notification_types.id, not null]
  email_notification boolean [not null, default: true]
  push_notification boolean [not null, default: true]
  sms_notification boolean [not null, default: false]
  internal_notification boolean [not null, default: true]
  updated_at timestamptz [not null]
  created_at timestamptz [not null]
}

Table student_notification {
  id uuid [primary key, not null, unique]
  student_id uuid [ref: > student.id, not null]
  notification_id uuid [ref: > notification.id, not null]
  status varchar[20] [not null, note: 'pending / sent / delivered / read / failed']
  channel varchar[20] [not null, note: 'email / push / sms / internal']
  created_at timestamptz [not null]
  sent_at timestamptz
  read_at timestamptz
}

Table employee_notification {
  id uuid [primary key, not null, unique]
  employee_id uuid [ref: > employee.id, not null]
  notification_id uuid [ref: > notification.id, not null]
  status varchar[20] [not null]
  channel varchar[20] [not null]
  created_at timestamptz [not null]
  sent_at timestamptz
  read_at timestamptz
}

Table teacher_application {
  id uuid [primary key, not null, unique]
  number varchar[50] [not null, unique, note: 'Номер заявки, например UV-2026-0001']
  state_id uuid [ref: > state.id, not null, note: 'Статус: draft, moderation, approved, rejected']
  // Шаг 1: Личные данные
  last_name varchar[48] [not null]
  first_name varchar[48] [not null]
  middle_name varchar[48]
  birth_date date [not null]
  email varchar[128] [not null]
  phone varchar[16] [not null]
  city varchar[64]
  // Шаг 5: Идеи по курсам
  course_topic varchar[256] [not null]
  course_description text
  target_audience varchar[20] [not null, note: 'beginners / intermediate / advanced / all']
  course_format varchar[20] [not null, note: 'video / live / hybrid / text']
  expected_duration varchar[128]
  reviewer_id uuid [ref: > employee.id, null]
  created_at timestamptz [not null, default: `now()`]
  updated_at timestamptz
  submitted_at timestamptz [note: 'Дата отправки заявки на модерацию']
}

Table teacher_education {
  id uuid [primary key, not null, unique]
  teacher_application_id uuid [ref: > teacher_application.id, not null]
  institution varchar[256] [not null]
  faculty varchar[256] [not null]
  grad_year int [not null]
  qualification varchar[20] [not null, note: 'bachelor / specialist / master / phd / doctor']
  study_form varchar[20] [note: 'fulltime / parttime / distance']
  diploma_file_id uuid [ref: > file.id, not null]
}

Table teacher_experience {
  id uuid [primary key, not null, unique]
  teacher_application_id uuid [ref: > teacher_application.id, not null]
  start_date date [not null]
  end_date date [note: 'null, если работает по настоящее время']
  organization varchar[256] [not null]
  position varchar[256] [not null]
  duties text
}

Table direction {
  id uuid [primary key, not null, unique]
  name varchar[128] [not null, unique]
  is_custom boolean [not null, default: false, note: 'true, если направление введено пользователем вручную']
  created_at timestamptz [not null, default: `now()`]
}

Table teacher_application_direction {
  id uuid [primary key, not null, unique]
  teacher_application_id uuid [ref: > teacher_application.id, not null]
  direction_id uuid [ref: > direction.id, not null]
}

Table teacher_application_notification {
  id uuid [primary key, not null, unique]
  teacher_application_id uuid [ref: > teacher_application.id, not null]
  notification_id uuid [ref: > notification.id, not null]
  status varchar[20] [not null, note: 'pending / sent / delivered / read / failed']
  channel varchar[20] [not null, default: 'email']
  created_at timestamptz [not null]
  sent_at timestamptz
  read_at timestamptz
}
````