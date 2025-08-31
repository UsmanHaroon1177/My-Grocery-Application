# 🛒 My Grocery Application

This project is a simple grocery website developed as part of the **Web Development Course Project**.  
It mimics a grocery shopping application (like Metro Cash & Carry) but is designed **from scratch** with creativity, without using any templates, CMS, or paid libraries.  

---

## 📂 Project Structure

The application contains **6 pages**, all connected through a common **header, navigation bar, and footer** following a single theme.

1. **Login / Sign-Up Page**
   - Login form (username + password).
   - Sign-up/registration form with user details.
   - Redirects to the Home page after login/sign-up.

2. **Home Page**
   - General introduction of the grocery website.
   - Images, text, and creative sections using `<div>` elements.

3. **Categories Page**
   - Displays grocery categories (fruits, vegetables, dairy, etc.).
   - Each item has:
     - Name & description.
     - Static **"Add to Cart"** button.
   - **"Go to Cart"** button navigates to the Cart page.

4. **Top Sellers Page**
   - Displays top-selling grocery items with:
     - Name, price, and description.
     - Static **"Add to Cart"** button.
   - **"Go to Cart"** button navigates to the Cart page.

5. **Cart Page**
   - Displays 3–5 chosen items in a **Bootstrap card layout**.
   - Shows item prices and the **calculated total bill**.
   - **"Proceed to Payment"** button navigates to the Payment page.

6. **Payment Page**
   - Contains a checkout form with fields:
     - Name
     - Contact Number
     - Email
     - Shipping Address
     - Payment Method
   - **"Place Order"** button redirects to the Home page.

---

## 🖼️ Flow of Navigation
- **Navigation Bar (Header):** Links to Home, Categories, Cart, and Top Sellers.
- From **Categories/Top Sellers** → Navigate to **Cart**.
- From **Cart** → Navigate to **Payment**.
- From **Payment** → Redirect to **Home**.

---

## ⚙️ Technologies Used
- **HTML5**
- **CSS3**
- **Bootstrap 5**

> ⚠️ No CMS (WordPress, Joomla, etc.) or paid libraries are used. All pages are built manually.

---

## 📁 Submission Instructions
- Submit all `.html` and `.css` files in a **ZIP folder**.
- The **ZIP file name** must follow the convention:  
