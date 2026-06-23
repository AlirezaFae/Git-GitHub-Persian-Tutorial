# 📚 Git & GitHub Persian Tutorial

This project is a complete and comprehensive educational guide for Git and GitHub **in Persian**, which has been typeset using LaTeX ($\LaTeX$).

### 🌟 Features & Contents
This tutorial covers the following key concepts:
* **Getting Started:** Git installation and global configurations.
* **Basic Commands:** Working with `status`, `add`, `commit`, and understanding file states (Tracked/Untracked).
* **Time Travel:** Viewing history (`log`), reverting changes, and mastering `checkout`, `reset`, and `revert`.
* **Branching & Merging:** Creating isolated environments and merging codes.
* **Remote Repositories:** Setting up SSH keys securely and connecting to GitHub.
* **Team Collaboration:** Working with collaborators, pushing, and pulling changes.
* **Best Practices:** Writing standard `README.md` files and managing `.gitignore`.

### 🛠️ How to Compile (Important)
This project uses the `xepersian` package for Persian typesetting and the `minted` package for high-quality syntax highlighting of console commands. To successfully compile the <code dir="ltr">**.tex**</code> file, follow these exact steps:

1. **Install TeX Distribution:** Make sure you have TeX Live or MiKTeX installed.
2. **Install Fonts:** Install the **Yas** and **Times New Roman** fonts on your operating system.
3. **Install Python & Pygments:** The `minted` package requires Python. Make sure Python is installed, then install the Pygments library by running this command in your terminal:
```bash
pip install Pygments
```
4. **Compile with Shell Escape:** You **must** compile the document using the XeLaTeX engine and enable the `-shell-escape` flag. Run the following command in your terminal:
```bash
xelatex -shell-escape "Learn Git & GitHub.tex"
```

---

<div dir="rtl">

# 📚 آموزش جامع گیت و گیت‌هاب

این پروژه، یک جزوه آموزشی کامل و جامع برای گیت و گیت‌هاب **به زبان فارسی** است که با استفاده از لاتک ($\LaTeX$) حروف‌چینی شده است.

### 🌟 سرفصل‌های آموزش
این جزوه تمامی مباحث ضروری برای تسلط بر گیت را پوشش می‌دهد:
* **راه‌اندازی اولیه:** نصب گیت در ویندوز و لینوکس و تنظیمات پیکربندی.
* **دستورات پایه:** درک وضعیت فایل‌ها، آماده‌سازی (<span dir="ltr">Stage</span>) و ثبت تغییرات (<span dir="ltr">Commit</span>).
* **سفر در زمان و اصلاحات:** مشاهده تاریخچه، لغو ایمن تغییرات و تفاوت بین دستورات <span dir="ltr"><code>reset</code></span>، <span dir="ltr"><code>revert</code></span> و <span dir="ltr"><code>checkout</code></span>.
* **مدیریت شاخه‌ها:** ساخت شاخه‌های موازی و ادغام کدهای تیم.
* **مخازن راه دور:** آموزش گام‌به‌گام ساخت و تنظیم کلیدهای <span dir="ltr"><code>SSH</code></span> برای اتصال امن.
* **کار تیمی:** اصول کلون کردن، دریافت و ارسال تغییرات در پروژه‌های مشترک.
* **استانداردسازی:** نحوه نوشتن فایل‌های <span dir="ltr"><code>README.md</code></span> با مارک‌داون و نادیده گرفتن فایل‌های زباله با <span dir="ltr"><code>.gitignore</code></span>.

### 🛠️ نحوه اجرا و کامپایل (بسیار مهم)
در این جزوه برای نمایش رنگی و زیبای کدهای ترمینال از پکیج <code dir="ltr">minted</code> و برای متون فارسی از پکیج <code dir="ltr">xepersian</code> استفاده شده است. برای اجرای بدون خطای کدهای این پروژه، مراحل زیر را با دقت دنبال کنید:

۱. ابتدا مطمئن شوید که توزیع تک (مثل <span dir="ltr">TeX Live</span> یا <span dir="ltr">MiKTeX</span>) را نصب دارید.
۲. فونت‌های **Yas** (یاس) و **Times New Roman** را روی سیستم‌عامل خود نصب کنید.
۳. **نصب پایتون:** پکیج <code dir="ltr">minted</code> برای اجرا به پایتون نیاز دارد. پایتون را نصب کرده و سپس دستور زیر را در ترمینال ویندوز یا لینوکس وارد کنید تا کتابخانه <code dir="ltr">Pygments</code> نصب شود:
</div>

```bash
pip install Pygments
```

<div dir="rtl">

۴. **کامپایل نهایی:** فایل لاتک را حتماً باید با موتور **XeLaTeX** و با استفاده از پرچم <code dir="ltr">-shell-escape</code> کامپایل کنید. برای این کار دستور زیر را در مسیر پروژه اجرا کنید:
</div>

```bash
xelatex -shell-escape "Learn Git & GitHub.tex"
```