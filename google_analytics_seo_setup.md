######### checklist post-launch task(24-48hours) ###############

1. Verify Site is Live and Accessible

# Checks for Accessibility:
- https://bhumiindustrial.com
- https://bhumiindustrial.com/robots.txt
- https://bhumiindustrial.com/sitemap.xml


# Check All pages return 200 OK :
- npx broken-link-checker https://bhumiindustrial.com


2. Set Up Google Search Console (Critical) 
Step-by-step:

Go to https://search.google.com/search-console

Click "Start now" and sign in with Google account

Add property → Choose "URL prefix" method

Enter: https://yourdomain.com 

Verification methods (choose one):

HTML file upload (easiest): Download file from GSC → upload to /public/ folder

DNS record (best for SSG): Add TXT record in Hostinger DNS

HTML meta tag: Add to your layout.jsx (you already have this in SeoWrapper)

Verify immediately after adding 


## After Verification 
3. Submit Sitemap to Google 
4. Request Indexing of Homepage 
Since you're verified, now you need to USE Search Console:

Step 1: Submit Your Sitemap (5 minutes)
javascript
1. In Search Console, look at LEFT SIDEBAR
2. Click "Sitemaps" (under Indexing section)
3. In "Add a new sitemap" box, type: sitemap.xml
4. Click "Submit"


Step 2:
javascript
1. Log into Google Search Console
2. Look at the LEFT SIDEBAR
3. Find the section labeled "Indexing" 
4. Click on "Pages" (this is the NEW name for Coverage report)

You're seeing "Processing data, please check again in a day or so" - this means:

You've Done Everything Right! 🎉
javascript
✓ DNS verification complete
✓ Sitemap submitted 
✓ Site is being crawled
✓ Google is now processing your pages

Step 3: Request Indexing for Homepage (1 minute)
javascript
1. Top search bar (at the very top of Search Console)
2. Type: https://bhumiindustrial.com
3. Press Enter
4. Click "Request Indexing" button

Step 4: Set Up Email Notifications (2 minutes)
javascript
1. Click settings icon (⚙️) bottom left
2. Click "User settings"
3. Check both boxes for email notifications
4. Save

5. Set Up Bing Webmaster Tools 
Don't ignore Bing (powers Yahoo and DuckDuckGo too):

Go to https://www.bing.com/webmasters

Add your site

Verify ownership (import from Google Search Console if possible)

Submit sitemap

#############  First Week Tasks ##########

6. Configure Google Analytics 4 

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-48WFX34589"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-48WFX34589');
</script>


Perfect 👍 I’ll give you the **complete fresh setup process** for:

Website → **Google Tag Manager** → **Google Analytics (GA4)**

This is the **correct professional method**.

---

# 🚀 COMPLETE GA4 + GTM SETUP (Fresh Account)

---

# ✅ PART 1: Create Google Analytics 4 (GA4)

---

## 🔹 Step 1: Create GA4 Account

1. Go to 👉 [https://analytics.google.com](https://analytics.google.com)
2. Click **Start Measuring**

---

## 🔹 Step 2: Create Account

* Account Name → Your Business Name
* Click **Next**

---

## 🔹 Step 3: Create Property

Fill:

* Property Name → Your Website Name
* Time Zone → India (GMT+5:30)
* Currency → INR ₹

Click **Next**

---

## 🔹 Step 4: Business Details

* Industry → Select your category
* Business Size → Small
* Select business goals (select all if unsure)

Click **Create**
Accept Terms & Conditions.

---

## 🔹 Step 5: Create Data Stream

Choose:

👉 **Web**

Enter:

* Website URL → [https://yourwebsite.com](https://yourwebsite.com)
* Stream Name → Website

Click **Create Stream**

---

## 🎯 IMPORTANT

Now you will see:

```
Measurement ID
G-XXXXXXXXXX
```

Example:

```
G-48WFX34589
```

⚡ Save this ID — you need it for GTM.

---

# ✅ PART 2: Create Google Tag Manager

---

## 🔹 Step 6: Create GTM Account

1. Go to 👉 [https://tagmanager.google.com](https://tagmanager.google.com)
2. Click **Create Account**

Fill:

* Account Name → Business Name
* Country → India
* Container Name → Your Website URL
* Target Platform → Web

Click **Create**
Accept Terms.

---

## 🔹 Step 7: Add GTM Code to Website

You will get:

```html
<!-- Head Code -->
<script>
GTM-XXXXXXX
</script>
```

and

```html
<!-- Body Code -->
<noscript>
GTM-XXXXXXX
</noscript>
```

---

### 📌 Add This:

✅ First script → inside `<head>`
✅ Second script → just after `<body>` tag

On **every page**

---

# ✅ PART 3: Connect GA4 Inside GTM

---

## 🔹 Step 8: Create GA4 Tag

Inside GTM:

1. Click **Tags**
2. Click **New**
3. Click **Tag Configuration**
4. Select:

👉 **Google Analytics: GA4 Configuration**

---

## 🔹 Step 9: Add Measurement ID

Paste:

```
G-XXXXXXXXXX
```

---

## 🔹 Step 10: Add Trigger

Click **Triggering**

Select:

👉 **All Pages**

Click **Save**

---

# ✅ PART 4: Publish

---

## 🔹 Step 11: Publish Container

1. Click **Submit**
2. Version Name → GA4 Setup
3. Click **Publish**

Now tracking is live.

---

# ✅ PART 5: Verify Tracking

---

## 🔹 Method 1 (Fastest)

1. Open your website in new tab
2. Go to **Google Analytics**
3. Click **Reports → Realtime**
4. You should see:

   * 1 active user (you)

---

## 🔹 Method 2 (Professional)

In GTM:

1. Click **Preview**
2. Enter website URL
3. Check if GA4 tag is firing

---

# 🎯 FINAL STRUCTURE (Correct Setup)

```
Website
   ↓
GTM (GTM-XXXXXXX)
   ↓
GA4 (G-XXXXXXXXXX)
```

---

# 🚨 Important Rules

❌ Do NOT paste GA4 gtag.js manually if using GTM
❌ Do NOT use two tracking methods
✅ Always publish after changes
✅ Keep Enhanced Measurement ON (inside GA4 → Data Stream)

---

# 🔥 After Setup You Can Track

* Page views
* Scroll tracking
* Button clicks
* Contact form submissions
* WhatsApp clicks
* Purchases
* Conversions

---

If you tell me your website type (React Vite / Next.js / PHP / Laravel), I’ll give you exact placement code for your project 👌
