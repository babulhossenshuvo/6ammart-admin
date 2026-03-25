# 6ammart Deployment Guide (cPanel & GitHub)

আপনার প্রজেক্টটি cPanel এবং GitHub-এর মাধ্যমে ডেভলপমেন্ট এবং ডেপ্লয় করার জন্য নিচের ধাপগুলো অনুসরণ করুন।

### আপনার তথ্য (Your Information):
- **GitHub Repo:** `https://github.com/babulhossenshuvo/6ammart-admin.git`
- **Subdomain:** `ecom.joldisoft.com`
- **Server Directory:** `/home/joldisoft/ecom.joldisoft.com`
- **cPanel URL:** `https://fsn1.parkns.com:2083`

---

### ধাপ ১ — cPanel-এ লগইন করুন
👉 এই লিংকে যান: [https://fsn1.parkns.com:2083](https://fsn1.parkns.com:2083)  
আপনার **Username** আর **Password** দিয়ে লগইন করুন।

### ধাপ ২ — Git™ Version Control খুলুন
1. cPanel-এর সার্চ বক্সে টাইপ করুন **"Git"**।
2. **Git™ Version Control** অপশনটি দেখাবে — সেটায় ক্লিক করুন।
3. **"Create"** বাটনে ক্লিক করুন।

### ধাপ ৩ — Repository তৈরি করুন
নিচের তথ্যগুলো সঠিক ঘরে বসান:

| ফিল্ড | তথ্য (Value) |
| :--- | :--- |
| **Clone URL** | `https://github.com/babulhossenshuvo/6ammart-admin.git` |
| **Repository Path** | `/home/joldisoft/ecom.joldisoft.com` |
| **Repository Name** | `6ammart` (অথবা আপনার পছন্দমতো) |

সব তথ্য দিয়ে **"Create"** বাটনে ক্লিক করুন। এটি আপনার গিট রিপোজিটরি সার্ভারে ক্লোন করবে।

### ধাপ ৪ — SSH কমান্ডের মাধ্যমে সেটআপ সম্পন্ন করুন
আপনার cPanel এর **Terminal** অথবা **SSH** এর মাধ্যমে নিচের কমান্ডগুলো এক এক করে রান করুন:

```bash
# প্রজেক্ট ডিরেক্টরিতে প্রবেশ করুন
cd ~/ecom.joldisoft.com

# কম্পোজার (Composer) ইন্সটল করুন
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php composer.phar install --no-dev --optimize-autoloader

# অ্যাপ্লিকেশন কি (Key) জেনারেট করুন
php artisan key:generate

# পারমিশন সেটিংস (Permissions)
chmod -R 775 storage bootstrap/cache

# স্টোরেজ লিংক তৈরি করুন
php artisan storage:link

# ডাটাবেস মাইগ্রেশন (Migration)
php artisan migrate --force

# ক্যাশ ক্লিয়ার এবং অপ্টিমাইজেশন
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

### .env ফাইল সেটিংস (Environment Configuration)
সার্ভারে প্রজেক্ট ক্লোন করার পর `.env.example` ফাইলকে `.env` নামে রিনেম করুন এবং নিচের তথ্যগুলো আপডেট করুন:

1. **APP_URL:** `https://ecom.joldisoft.com`
2. **Database:** আপনার cPanel থেকে তৈরি করা ডাটাবেস নাম, ইউজারনেম এবং পাসওয়ার্ড বসান।
   ```env
   DB_DATABASE=your_db_name
   DB_USERNAME=your_db_user
   DB_PASSWORD=your_db_password
   ```

এখন আপনার সাইটটি লাইভ হওয়ার জন্য প্রস্তুত!
