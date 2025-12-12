# SC Clean Gmail Theme

**A custom stylesheet to transform Gmail into a modern, clean, and distraction-free workspace.**

This CSS script removes visual clutter, applies a modern "Glassmorphism" effect, and rounds off harsh corners to give Gmail a softer, more polished look.

## 📸 Screenshots

![Gmail Theme Preview Main](https://i.imgur.com/qLofrj2.png)

## ✨ Features

* **Modern UI:** Rounded corners on emails, search bars, and buttons.
* **Glassmorphism:** Subtle blur and transparency effects on the "Compose" window and right-click menus.
* **Decluttered Header:** Hides unnecessary help/settings buttons for a cleaner top bar.
* **Custom "Compose" Button:** A distinctive, redesigned button with a custom icon.
* **Focus Mode:** Adjusted zoom levels for the mail list and reading pane to improve readability.
* **Blue Accent Theme:** A consistent professional blue color scheme (`#4d90f0`).

## 🚀 How to Install

You can easily apply this theme using a browser extension that allows you to inject custom CSS into websites.

### Step 1: Install the Extension
We recommend using **User JavaScript and CSS** for Chrome/Edge/Brave.

[**📥 Download from Chrome Web Store**](https://chromewebstore.google.com/detail/user-javascript-and-css/nbhcbdghjpllgmfilhnhkllmkecfmpld)

### Step 2: Add the Script
1. Open **Gmail** (mail.google.com) in your browser.
2. Click the **User JavaScript and CSS** extension icon in your browser toolbar.
3. Click the **"Add New"** button (usually on the sidebar).
4. In the right-hand pane labeled **CSS**, paste the entire CSS code from sc-gmail-theme.css
   * *Note: Leave the JavaScript pane empty.*
5. Click **Save** (or press `Ctrl` + `S`).
6. Reload your Gmail tab to see the changes immediately.

## 🎨 Customization

You can easily tweak the look and feel by modifying the variables at the very top of the script (under `:root`):

```css
:root {
  --theme-color: #4d90f0;   /* Change the main accent color */
  --mail-list-zoom: 90%;    /* Adjust size of the inbox list */
  --content-zoom: 110%;     /* Adjust size of the email text */
  --composer-zoom: 110%;    /* Adjust size of the compose window */
}
