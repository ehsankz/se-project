<div dir="rtl">

# جلسهٔ سوم | مدل‌سازی رزرو

## نمودار موارد کاربرد

![نقش‌های بیمار، پزشک و پذیرش و پنج کاربرد سامانه](assets/use-case.svg)

مدیر درمانگاه روی سیاست دسترسی اثر داره. در محدودهٔ این نسخه عملیات مستقیمی در سامانه انجام نمی‌ده، برای همین در نمودار بازیگر جدا نداره.

**سناریوی UC1** نوبت ۹:۱۵ هنوز آزاده. بیمار و پذیرش هر دو اون رو می‌بینن. درخواست پذیرش زودتر قطعی می‌شه. بیمار موقع تأیید پیام «این ساعت پر شد» می‌بینه، زمان ۹:۳۰ رو انتخاب می‌کنه و کد پیگیری می‌گیره. [پیش‌شرط‌ها و استثناها](REQUIREMENTS.md) برای هر دو کانال مشترک‌اند.

## نمودار فعالیت

</div>

```mermaid
flowchart TD
    Start((●)) --> Pick[انتخاب پزشک و روز]
    Pick --> List[دریافت زمان‌های آزاد]
    List --> Any{زمان آزاد داریم؟}
    Any -->|خیر| Other[پیشنهاد روز دیگر]
    Other --> Pick
    Any -->|بله| Select[انتخاب ساعت و تأیید]
    Select --> Valid{مجوز و زمان معتبرند؟}
    Valid -->|خیر| Reject[رد درخواست]
    Valid -->|بله| Save[تلاش برای ثبت اتمی]
    Save --> Result{نتیجه}
    Result -->|تعارض| Refresh[اعلام پر شدن ساعت]
    Refresh --> List
    Result -->|موفق| Receipt[نمایش کد پیگیری]
    Result -->|خطای ذخیره| Undo[بازگرداندن تراکنش و اعلام خطا]
    Receipt --> Done((◉))
    Reject --> Done
    Undo --> Done
```

<div dir="rtl">

## کلاس‌ها و رابطه‌ها

هر پزشک چند شیفت داره و هر شیفت از چند وقت تشکیل می‌شه. یک وقت در طول زمان می‌تونه چند سابقهٔ رزرو داشته باشه. اگه نوبت قبلی لغو شده باشه، رزرو جدید رکورد خودش رو می‌گیره.

</div>

```mermaid
classDiagram
    class Patient {
        +String id
        +String name
    }
    class Doctor {
        +String id
        +String name
    }
    class Shift {
        +DateTime start
        +DateTime finish
        +createSlots()
    }
    class Slot {
        +String id
        +DateTime start
        +isAvailable(now) bool
    }
    class Appointment {
        +String code
        +String status
        +cancel(now)
    }
    class BookingController {
        +reserve(patientId, slotId, requestId)
        +cancel(appointmentId)
    }
    class BookingStore {
        <<interface>>
        +reserveOnce()
        +cancelActive()
    }
    Doctor "1" -- "0..*" Shift : works
    Shift "1" *-- "1..*" Slot : contains
    Slot "1" -- "0..*" Appointment : history
    Patient "1" -- "0..*" Appointment : books
    BookingController ..> BookingStore : uses
    BookingController ..> Appointment : returns
```

<div dir="rtl">

لوزی پُر رابطهٔ ترکیب رو نشون می‌ده. هر وقت متعلق به یک شیفته. خط ساده ارتباط بین موجودیت‌هاست و فلش نقطه‌چین وابستگی کنترل‌گر به قرارداد ذخیره‌سازی رو نشون می‌ده. محدودیت «حداکثر یک رزرو فعال» روی تاریخچهٔ هر وقت اعمال می‌شه.

### کارت CRC

| کلاس | مسئولیت | همکار |
| --- | ---: | --- |
| BookingController | دریافت شناسهٔ بیمار و زمان، بررسی مجوز، هماهنگی رزرو و تبدیل نتیجه به رسید یا تعارض | BookingStore، Appointment، سرویس دسترسی |
| BookingController | بررسی اجازهٔ لغو و انتخاب رزرو بر اساس شناسهٔ خودش | Appointment، BookingStore |

## نمودار توالی یک رزرو

</div>

```mermaid
sequenceDiagram
    actor P as Patient
    participant UI as Calendar
    participant C as BookingController
    participant DB as BookingStore
    P->>UI: Confirm 09:15
    UI->>C: reserve(patientId, slotId, requestId)
    C->>C: check permissions
    C->>DB: reserveOnce(patientId, slotId, requestId)
    alt saved or same request
        DB-->>C: receipt
        C-->>UI: tracking code
        UI-->>P: نمایش رسید
    else slot taken by someone else
        DB-->>C: SLOT_TAKEN
        C-->>UI: refresh available slots
        UI-->>P: انتخاب ساعت دیگر
    end
```

<div dir="rtl">

[نیازمندی‌ها](REQUIREMENTS.md) · [طراحی ماژول‌ها](DESIGN_CONCEPTS.md)

</div>
