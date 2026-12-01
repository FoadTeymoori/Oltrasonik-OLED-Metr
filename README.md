<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:061A2B,50:007C91,100:00D4FF&height=220&section=header&text=Ultrasonic%20OLED%20Meter&fontSize=42&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn&desc=متر%20فاصله‌سنج%20دیجیتال&descSize=20&descAlignY=62" width="100%" alt="Ultrasonic OLED Meter header">

# 📏 Oltrasonik-OLED-Metr
### متر دیجیتال | اندازه‌گیری فاصله با امواج فراصوت

<p>
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Ultrasonic-Distance%20Sensing-007C91?style=for-the-badge" alt="Ultrasonic distance sensing">
  <img src="https://img.shields.io/badge/OLED-Digital%20Display-111111?style=for-the-badge" alt="OLED display">
</p>

**اندازه‌گیری فاصله، با نمایش خوانا و لحظه‌ای روی OLED.**

</div>

---

## ✨ درباره پروژه

**Oltrasonik-OLED-Metr** یک متر دیجیتال جمع‌وجور است که فاصله تا مانع را با کمک حسگر فراصوت اندازه‌گیری می‌کند و نتیجه را روی نمایشگر OLED نشان می‌دهد. این پروژه نمونه‌ای کاربردی برای آشنایی با آردوینو، دریافت داده از حسگر و نمایش اطلاعات است.

## 🚀 قابلیت‌ها

- 📡 اندازه‌گیری فاصله با حسگر اولتراسونیک
- 🖥️ نمایش مقدار اندازه‌گیری‌شده روی OLED
- 🔄 به‌روزرسانی پیوسته اطلاعات
- 🧩 نمونه‌ای مناسب برای یادگیری و توسعه پروژه‌های آردوینویی

## 🖼️ نمای پروژه

<div align="center">
  <img width="95%" alt="نمای پروژه Oltrasonik-OLED-Metr" src="https://github.com/user-attachments/assets/cbe5c236-ee17-4b77-bf31-d376fd2f0408" />
</div>

## ⚙️ روند کار

```mermaid
flowchart LR
    A["📡 حسگر فراصوت"] -->|"ارسال و دریافت موج"| B["🧠 آردوینو"]
    B -->|"محاسبه فاصله"| C["🖥️ نمایشگر OLED"]
    C --> D["📏 نمایش نتیجه"]
```

## 🧰 فناوری‌ها

<p align="center">
  <img src="https://skillicons.dev/icons?i=arduino,cpp&perline=4" alt="Arduino and C++">
</p>

## 💡 ایده‌هایی برای توسعه

- نمایش واحدهای سانتی‌متر و اینچ یا امکان جابه‌جایی بین آن‌ها
- افزودن هشدار دیداری یا صوتی برای فاصله‌های تعیین‌شده
- نمایش پیام مناسب در صورت خارج‌بودن جسم از محدوده اندازه‌گیری
- بهبود خوانایی رابط OLED با نمایش نوار یا نشانگر فاصله

## ⚠️ نکته

دقت اندازه‌گیری می‌تواند با توجه به نوع حسگر، سطح و زاویه مانع و شرایط محیط تغییر کند؛ بنابراین این پروژه برای یادگیری و استفاده‌های آزمایشی مناسب است.

---

<div align="center">

### ساخته‌شده با Arduino و C++

<sub>Measure smarter. Build freely.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:061A2B,50:007C91,100:00D4FF&height=100&section=footer" width="100%" alt="Footer">

</div>
