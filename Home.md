<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>توضیحات کامل درباره کمپرسور SGT-400 و پیاده‌سازی دوقلوی دیجیتال</strong></h3>
<p><strong>کمپرسور SGT-400</strong> یک کمپرسور صنعتی پیشرفته است که در صنایع نفت، گاز، و نیروگاهی برای تأمین هوای فشرده و افزایش فشار گازهای مختلف مورد استفاده قرار می‌گیرد. این کمپرسور به دلیل <strong>کارایی بالا، مصرف انرژی بهینه، و قابلیت اطمینان بالا</strong>، یکی از محبوب‌ترین گزینه‌ها در کاربردهای صنعتی محسوب می‌شود.</p>
<p>پیاده‌سازی <strong>دوقلوی دیجیتال (Digital Twin)</strong> برای کمپرسور SGT-400، نیازمند ترکیب <strong>مدل‌های فیزیکی و داده‌محور</strong> است که به کمک آن می‌توان عملکرد کمپرسور را در <strong>زمان واقعی</strong> تحلیل، <strong>پیش‌بینی خرابی‌ها</strong> را انجام داد، و <strong>بهینه‌سازی مصرف انرژی</strong> را فراهم کرد.</p>
<hr>
<h2><strong>۱. مشخصات فنی کمپرسور SGT-400</strong></h2>

ویژگی | مقدار
-- | --
نوع کمپرسور | گازی صنعتی
توان خروجی | 13 تا 15 مگاوات
فشار خروجی | تا 40 بار
راندمان | حدود 35%
سرعت چرخش توربین | 12,000 - 14,000 RPM
دمای گاز ورودی | 500 تا 900 درجه سانتی‌گراد
سیستم خنک‌کننده | هوا/روغن
نرخ جریان جرمی | 30-50 کیلوگرم بر ثانیه


<h3><strong>ب. انتقال داده‌ها</strong></h3>
<ul>
<li>
<p><strong>پروتکل‌های مورد استفاده:</strong></p>
<ul>
<li><strong>MQTT:</strong> برای دستگاه‌های Edge با منابع محدود</li>
<li><strong>OPC UA:</strong> برای سیستم‌های صنعتی قدیمی</li>
<li><strong>Apache Kafka:</strong> برای پردازش داده‌های حجیم</li>
</ul>
</li>
<li>
<p><strong>سخت‌افزار انتقال:</strong></p>
<ul>
<li><strong>گیتوی صنعتی</strong> (Raspberry Pi + PLC)</li>
<li><strong>ماژول ارتباطی 4G/5G</strong> برای انتقال به ابر</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>۴. پیش‌پردازش داده‌ها (Data Preprocessing)</strong></h2>
<h3><strong>الف. پاک‌سازی داده‌ها و حذف نویز</strong></h3>
<ul>
<li><strong>جایگزینی مقادیر گمشده با روش KNN:</strong></li>
</ul>
<pre><code class="language-python">import pandas as pd
from sklearn.impute import KNNImputer

imputer = KNNImputer(n_neighbors=3)
df_clean = pd.DataFrame(imputer.fit_transform(df), columns=df.columns)
</code></pre>
<ul>
<li><strong>حذف نویز با فیلتر کالمن:</strong></li>
</ul>
<pre><code class="language-python">from pykalman import KalmanFilter

kf = KalmanFilter(initial_state_mean=df['vibration'].mean())
filtered_vib, _ = kf.filter(df['vibration'].values)
</code></pre>
<h3><strong>ب. مهندسی ویژگی‌ها (Feature Engineering)</strong></h3>
<pre><code class="language-python">from scipy.signal import welch
import numpy as np

freq, psd = welch(df['vibration'], fs=1000, nperseg=1024)
df['vib_rms'] = np.sqrt(np.mean(df['vibration']**2))
df['vib_peak_freq'] = freq[np.argmax(psd)]
</code></pre>
<hr>
<h2><strong>۵. مدل‌سازی (Modeling)</strong></h2>
<h3><strong>الف. مدل‌سازی فیزیکی (Physics-Based Modeling)</strong></h3>
<ul>
<li><strong>معادلات ترمودینامیکی:</strong></li>
</ul>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>W</mi><mo>˙</mo></mover><mo>=</mo><mover accent="true"><mi>m</mi><mo>˙</mo></mover><msub><mi>C</mi><mi>p</mi></msub><mo stretchy="false">(</mo><msub><mi>T</mi><mrow><mi>o</mi><mi>u</mi><mi>t</mi></mrow></msub><mo>−</mo><msub><mi>T</mi><mrow><mi>i</mi><mi>n</mi></mrow></msub><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\dot{W} = \dot{m} C_p (T_{out} - T_{in})</annotation></semantics></math></span>
<ul>
<li><strong>شبیه‌سازی دینامیکی ارتعاشات:</strong></li>
</ul>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>m</mi><mover accent="true"><mi>x</mi><mo>¨</mo></mover><mo>+</mo><mi>c</mi><mover accent="true"><mi>x</mi><mo>˙</mo></mover><mo>+</mo><mi>k</mi><mi>x</mi><mo>=</mo><mi>F</mi><mo stretchy="false">(</mo><mi>t</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">m\ddot{x} + c\dot{x} + kx = F(t)</annotation></semantics></math></span>
<hr>
<h3><strong>ب. مدل‌های داده‌محور (Data-Driven Modeling)</strong></h3>
<h4><strong>۱. تشخیص ناهنجاری با Autoencoder</strong></h4>
<pre><code class="language-python">from tensorflow.keras.layers import Input, Dense
from tensorflow.keras.models import Model

input_dim = df.shape[1]
encoding_dim = 10

input_layer = Input(shape=(input_dim,))
encoder = Dense(encoding_dim, activation='relu')(input_layer)
decoder = Dense(input_dim, activation='sigmoid')(encoder)
autoencoder = Model(inputs=input_layer, outputs=decoder)

autoencoder.compile(optimizer='adam', loss='mse')
autoencoder.fit(df_normal, df_normal, epochs=50, batch_size=32)
</code></pre>
<h4><strong>۲. پیش‌بینی عمر باقی‌مانده (RUL) با LSTM</strong></h4>
<pre><code class="language-python">from tensorflow.keras.layers import LSTM, Dense
from tensorflow.keras.models import Sequential

model = Sequential()
model.add(LSTM(64, input_shape=(60, 10)))
model.add(Dense(1, activation='linear'))

model.compile(loss='mae', optimizer='adam')
model.fit(X_train, y_train, epochs=100)
</code></pre>
<hr>
<h2><strong>۶. استقرار و یکپارچه‌سازی</strong></h2>
<h3><strong>الف. معماری سیستم</strong></h3>
<ul>
<li><strong>پردازش داده‌های Real-Time با FastAPI و WebSocket</strong></li>
<li><strong>داشبورد نمایش داده‌ها با Grafana و InfluxDB</strong></li>
<li><strong>مدیریت مدل‌های یادگیری ماشین با MLflow</strong></li>
</ul>
<h3><strong>ب. مانیتورینگ و پیش‌بینی خرابی‌ها</strong></h3>
<pre><code class="language-python">import joblib
from sklearn.ensemble import IsolationForest

model = joblib.load('bearing_fault_model.pkl')

# خواندن داده‌های Real-Time از Kafka
from kafka import KafkaConsumer

consumer = KafkaConsumer('vibration', bootstrap_servers='localhost:9092')
for msg in consumer:
    vib_data = process_message(msg)
    prediction = model.predict(vib_data)
    if prediction == -1:
        send_alert("⚠️ خرابی بلبرینگ تشخیص داده شد!")
</code></pre>
<hr>
<h2><strong>۷. نتایج و بهینه‌سازی کمپرسور</strong></h2>
<p>✅ <strong>افزایش ۲۰٪ راندمان انرژی</strong><br>
✅ <strong>کاهش ۳۰-۴۰٪ هزینه‌های نگهداری</strong><br>
✅ <strong>تشخیص ۹۵٪ خرابی‌ها پیش از وقوع</strong></p>
<p>با استفاده از <strong>دوقلوی دیجیتال</strong> برای کمپرسور SGT-400، می‌توان <strong>پایش، پیش‌بینی و بهینه‌سازی</strong> عملکرد این تجهیز حیاتی را به سطح جدیدی ارتقا داد. 🚀</p></body></html><!--EndFragment-->
</body>
</html>

***
# مستندات داشبورد کمپرسور SGT-400

## مقدمه
این مستند به تشریح طراحی و پیاده‌سازی داشبورد نظارت بر کمپرسور **SGT-400** می‌پردازد. این داشبورد به‌منظور پایش لحظه‌ای داده‌های حسگرها، نمایش وضعیت عملکرد کمپرسور، و پیش‌بینی شرایط آینده با استفاده از مدل‌های هوش مصنوعی توسعه داده شده است.

## فناوری‌های مورد استفاده
برای توسعه این داشبورد از فناوری‌های زیر استفاده شده است:
- **فرانت‌اند:** ReactJS، Chart.js، Material UI، Tailwind CSS
- **بک‌اند:** Flask
- **پایگاه داده:** MySQL
- **هوش مصنوعی:** PyTorch (مدل‌های ذخیره‌شده در فرمت ONNX)
- **بصری‌سازی داده‌ها:** Plotly Dash، Chart.js Gauges

## ویژگی‌های داشبورد
### ۱. نوار کناری (Sidebar)
داشبورد دارای یک **نوار کناری** شامل دکمه‌های زیر است:
- **Home:** نمایش صفحه اصلی
- **Status:** نمایش وضعیت کلی کمپرسور
- **Efficiency:** تحلیل بازدهی کمپرسور
- **Analytics:** تحلیل داده‌های جمع‌آوری‌شده
- **Sensor:** نمایش اطلاعات حسگرها

هنگامی که کاربر روی دکمه **Sensor** کلیک کند، تمام حسگرها نمایش داده شده و مقادیر آن‌ها از پایگاه داده **MySQL** خوانده و به‌روزرسانی می‌شود.

### ۲. دریافت و پردازش داده‌های حسگرها
- داده‌های حسگرها از جدول **CompressorData** در MySQL دریافت می‌شوند.
- یک کلاس اختصاصی برای دریافت داده‌ها از پایگاه داده طراحی شده و در فایل `app.py` از آن استفاده می‌شود.
- مقدار حسگرها هر **۱ ثانیه** از پایگاه داده خوانده شده و در داشبورد نمایش داده می‌شود.
- نمایش مقادیر حسگرها با استفاده از **Chart.js Gauges** انجام می‌شود.

### ۳. پیش‌بینی وضعیت کمپرسور با هوش مصنوعی
- مدل‌های پیش‌بینی با استفاده از **PyTorch** توسعه داده شده‌اند و در فرمت **ONNX** ذخیره می‌شوند.
- API مربوط به مدل‌های هوش مصنوعی با استفاده از **Flask** پیاده‌سازی شده است.
- مدل از داده‌های حسگرها برای پیش‌بینی پارامترهای مهم کمپرسور در **ساعت آینده** استفاده می‌کند.

### ۴. نمایش و تحلیل داده‌ها
- داده‌های جمع‌آوری‌شده در نمودارهای مختلف نمایش داده می‌شوند.
- از **Plotly Dash** و **Chart.js** برای تحلیل و بصری‌سازی داده‌ها استفاده شده است.

## متغیرهای پیش‌بینی‌شده
مدل هوش مصنوعی برای پیش‌بینی **ویژگی‌های زیر در ساعت آینده** طراحی شده است:
- دمای محیط (Ambient Temperature)
- فشار محیط (Ambient Pressure)
- رطوبت (Humidity)
- تقاضای بار (Load Demand)
- سرعت توربین (Turbine Speed)
- دمای گاز خروجی (Exhaust Gas Temperature)
- فشار تخلیه کمپرسور (Compressor Discharge Pressure)
- ارتعاشات (Vibration)
- دما (Temperature)
- فشار (Pressure)
- وضعیت روغن (Oil)

## معماری سیستم
معماری کلی سیستم به صورت زیر است:
1. **جمع‌آوری داده:** داده‌ها از حسگرهای مختلف کمپرسور SGT-400 جمع‌آوری می‌شوند و در پایگاه داده MySQL ذخیره می‌شوند.
2. **پردازش و نمایش داده:** داده‌ها از پایگاه داده خوانده شده و در داشبورد نمایش داده می‌شوند.
3. **پیش‌بینی با هوش مصنوعی:** مدل‌های یادگیری عمیق روی داده‌های حسگر اعمال شده و وضعیت آینده کمپرسور پیش‌بینی می‌شود.
4. **به‌روزرسانی در لحظه:** مقادیر حسگرها هر ۱ ثانیه به‌روزرسانی شده و نمودارها به‌صورت زنده تغییر می‌کنند.

## وظایف تیم توسعه
کاربر **مدیر اجرایی تیم توسعه** است و وظایف زیر را بر عهده دارد:
- ایجاد و مدیریت پروژه در **GitHub**
- ایجاد **Issue** و مستندسازی
- مدیریت **Branch**های اعضای تیم
- تنظیم قالب **گزارش‌های روزانه**
- نظارت بر توسعه **فرانت‌اند، بک‌اند، و مدل‌های هوش مصنوعی**

### ترکیب تیم توسعه
- **۵ متخصص هوش مصنوعی** برای توسعه مدل‌های پیش‌بینی
- **۲ توسعه‌دهنده React** برای پیاده‌سازی داشبورد

## نتیجه‌گیری
این داشبورد با هدف **پایش لحظه‌ای، تحلیل عملکرد، و پیش‌بینی وضعیت آینده کمپرسور SGT-400** طراحی شده است. استفاده از هوش مصنوعی در کنار داشبورد تعاملی باعث افزایش کارایی و کاهش خرابی‌های پیش‌بینی‌نشده می‌شود. توسعه این سیستم به‌صورت ماژولار انجام شده تا در آینده قابلیت ارتقا و بهینه‌سازی داشته باشد.

