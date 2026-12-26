<div dir="rtl">

# جلسهٔ پنجم | معماری لایه‌ای درمانگاه

بیمار و پذیرش دو صفحهٔ متفاوت دارن، ولی در نهایت هر دو یک سرویس رزرو رو صدا می‌زنن. اگه فردا رزرو از تلفن همراه هم اضافه بشه، همون قانون رزرو سر جاش می‌مونه.

## نمای اجزا

</div>

```mermaid
flowchart TB
    subgraph UI["Presentation"]
        Web["Patient calendar"]
        Desk["Reception"]
        Day["Doctor schedule"]
    end
    subgraph App["Application"]
        Booking["BookingController"]
        Schedule["ScheduleService"]
        Access["AccessPolicy"]
        Store["BookingStore · interface"]
        Slots["ScheduleStore · interface"]
    end
    subgraph Domain["Domain"]
        Appt["Appointment"]
        Shift["Shift / Slot"]
    end
    subgraph Infra["Infrastructure"]
        Adapter["SQL adapters"]
        DB[(Clinic DB)]
    end
    Web & Desk --> Booking
    Web & Desk & Day --> Schedule
    Booking & Schedule --> Access
    Booking --> Appt
    Booking --> Store
    Schedule --> Shift
    Schedule --> Slots
    Adapter -. implements .-> Store
    Adapter -. implements .-> Slots
    Adapter --> DB
    style UI fill:#dbeafe,stroke:#6493cf,color:#102a43
    style App fill:#ccfbf1,stroke:#229688,color:#102a43
    style Domain fill:#fef3c7,stroke:#d69d42,color:#102a43
    style Infra fill:#e2e8f0,stroke:#64748b,color:#102a43
```

<div dir="rtl">

فلش‌های پیوسته وابستگی اجزا رو نشون می‌دن. فلش‌های نقطه‌چین یعنی پیاده‌سازی یک قرارداد. در زمان اجرا، پیاده‌سازی SQL به سرویس داده می‌شه و کلاس‌های دامنه به پایگاه داده وابسته نیستن.

## قراردادهای لایهٔ کاربرد

هویت و نقش از نشست معتبر به دست میاد. بیمار فقط برای خودش عمل می‌کنه. پذیرش می‌تونه با مجوز برای بیمار مشخص‌شده درخواست بده. جدول، ورودی‌های کاری هر فراخوانی رو نشون می‌ده.

| قرارداد | خروجی موفق | پاسخ جایگزین |
| --- | --- | --- |
| `addShift(doctorId, start, end)` | Shift + Slot[] | INVALID_RANGE / OVERLAP |
| `listFree(doctorId, date)` | Slot[] | فهرست خالی |
| `reserve(patientId, slotId, requestId)` | Receipt(code, doctorId, start) | SLOT_TAKEN / EXPIRED / FORBIDDEN |
| `cancel(appointmentId)` | Cancelled(code) | ALREADY_CANCELLED / STARTED / FORBIDDEN |
| `daily(doctorId, date)` | Appointment[] | FORBIDDEN |
| `can(actor, action, resource)` | true | false |

## قراردادهای زیرساخت

- **ScheduleStore** با `saveShiftWithSlots(shift, slots)` شیفت و وقت‌ها رو یکجا ذخیره می‌کنه. `freeSlots(doctorId, date, now)` فقط وقت‌های آزاد آینده و `activeDay(doctorId, date)` نوبت‌های فعال به ترتیب ساعت رو برمی‌گردونه.
- **BookingStore** با `reserveOnce(patientId, slotId, requestId)` رزرو رو ثبت می‌کنه. `cancelActive(appointmentId, now)` فقط همون رزرو فعال آینده رو به وضعیت لغوشده می‌بره.

### چرا ساعت ۹:۱۵ دوبار رزرو نمی‌شه؟

برای مثال، در PostgreSQL می‌شه شرط یکتایی رو فقط روی رزروهای فعال گذاشت.

</div>

```sql
CREATE UNIQUE INDEX one_active_per_slot
ON appointments(slot_id) WHERE status = 'ACTIVE';

CREATE UNIQUE INDEX one_request_per_patient
ON appointments(patient_id, request_id);
```

<div dir="rtl">

۱. سرویس بعد از بررسی مجوز، برای همون بیمار و شناسهٔ درخواست دنبال رسید قبلی می‌گرده. استفادهٔ دوباره از همون شناسه با ساعت متفاوت رد می‌شه.

۲. داخل تراکنش، رکورد وقت قفل و شناسهٔ درخواست دوباره بررسی می‌شه. بدون رسید قبلی، زمان شروع و ظرفیت کنترل می‌شه. فقط بعد از قطعی شدن تراکنش رسید برمی‌گرده.

۳. اگه دو درخواست مستقل برای یک ساعت برسن، درخواست دوم به‌جای دریافت اطلاعات نفر اول، پاسخ SLOT_TAKEN می‌گیره. اگه درخواست تکراری باشه، رسید قبلی همراه وضعیت فعلی برمی‌گرده. لغو با شناسهٔ خود نوبت انجام می‌شه تا رزرو بعدی اون ساعت دست‌نخورده بمونه.

این کد فقط دو قید مدل داده رو نشون می‌ده. ساخت جداول، سرویس و رابط کاربری خارج از محدودهٔ این پنج جلسه است.

[طراحی ماژول‌ها](DESIGN_CONCEPTS.md) · [فهرست پروژه](README.md)

</div>
