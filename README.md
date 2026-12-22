<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:061A2B,50:007C91,100:00D4FF&height=220&section=header&text=Ultrasonic%20OLED%20Meter&fontSize=42&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn&desc=متر%20%20دیجیتال&descSize=20&descAlignY=62" width="100%" alt="Ultrasonic OLED Meter header">



<p>
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Ultrasonic-Distance%20Sensing-007C91?style=for-the-badge" alt="Ultrasonic distance sensing">
  <img src="https://img.shields.io/badge/OLED-Digital%20Display-111111?style=for-the-badge" alt="OLED display">
</p>


## ✨ درباره پروژه

پروژه ما یک متر دیجیتال جمع‌وجور است که فاصله تا مانع را با استفاده از سنسور التراسونیک اندازه‌گیری می‌کند و نتیجه را روی نمایشگر OLED نشان می‌دهد.


<div align="center">
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/38e00c3e-0a5b-48ed-b6b7-e45c1ba63f8b" />
</div>




⚠️ دقت و اندازه‌گیری میتونه با توجه به نوع سنسور، سطح و زاویه مانع و شرایط محیط تغییر کنه؛ این پروژه بیشتر جنبه یادگیری داره.

## 🔌 اتصالات سخت‌افزاری (Hardware & Wiring)

در این پروژه از سنسور اولتراسونیک **HC-SR04** برای اندازه‌گیری فاصله و نمایشگر **OLED I2C** برای نمایش مقدار اندازه‌گیری‌شده استفاده شده است.



| قطعه | پایه قطعه | پایه آردوینو |
|---|---|---|
| HC-SR04 | VCC | 5V |
| HC-SR04 | GND | GND |
| HC-SR04 | TRIG | D7 |
| HC-SR04 | ECHO | D6 |
| OLED | VCC | 5V |
| OLED | GND | GND |
| OLED | SDA | SDA |
| OLED | SCL | SCL |


<img src="https://capsule-render.vercel.app/api?type=waving&color=0:061A2B,50:007C91,100:00D4FF&height=100&section=footer" width="100%" alt="Footer">

</div>
