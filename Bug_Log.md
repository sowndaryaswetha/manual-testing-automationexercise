# Bug Log: automationexercise.com

Manual testing of https://automationexercise.com (practice e-commerce site).

- **Browser:** Chrome (desktop and mobile view)
- **Areas tested:** Signup, Login, Products, Cart, Checkout, Contact Us
- **Bugs found:** 20 (High 1, Medium 8, Low 11)

## Summary

| ID | Page | Title | Severity | Screenshot |
|---|---|---|---|---|
| 1 | Signup | No password validation: weak, spaces-only and very long passwords are accepted | Medium | [View](https://drive.google.com/file/d/1Ka56slc6FrNy71tCnMPBzrd4jPEZgWQ4/view?usp=sharing) |
| 2 | Signup | Mobile number field accepts letters and very long numbers | Low | [View](https://drive.google.com/file/d/1HZ6Qr0Pri4p_LDlLIuT1hXC-ttRVrWS3/view?usp=sharing) |
| 3 | Signup | Pincode (Zipcode) field accepts letters and very long numbers | Low | [View](https://drive.google.com/file/d/1jky6_BYcMDmIWKKZYaPS0MvT__aRfuuF/view?usp=sharing) |
| 4 | Home | Hover overlay repeats price, name and Add to cart, and hides the product image | Low | [View](https://drive.google.com/file/d/1PFopRv01AqDvxvOebs14LLuQT4OLOnV6/view?usp=drive_link) |
| 5 | Home | Features Items grid has uneven spacing and some cards are missing or misaligned | Low | [View](https://drive.google.com/file/d/1aM19zv3_3wBgEibLKJYgaeMc8TOpxHPv/view?usp=sharing) |
| 6 | Home, Products | Some product images intermittently do not load | Low | Not available (intermittent) |
| 7 | Products | No option to clear or reset search results | Low | [View](https://drive.google.com/file/d/1aofWma9nj4GpFLNk12ZL9bZpyoOCgf6C/view?usp=sharing) |
| 8 | Products | No "no results found" message when a search has no matching products | Medium | [View](https://drive.google.com/file/d/1zsg7bI5Iy_e-0myHJdLobkDIivB_TNqp/view?usp=sharing) |
| 9 | Products | Kids > Dress category shows shorts and tops products | Medium | [View](https://drive.google.com/file/d/1iUjBEfypwAgE6ytnqmmGVAXU5WshifJS/view?usp=sharing) |
| 10 | Product Details, Cart | Negative quantity (-999) is accepted and the cart shows a negative quantity and total | **High** | [View](https://drive.google.com/file/d/1GifNdJohFkbUVttL2ekpBXo21HnTcGjU/view?usp=sharing) |
| 11 | Product Details | Quantity 0 is accepted and the item is added to the cart with quantity 0 | Medium | [View](https://drive.google.com/file/d/1taMODF1gHJb7lyVpNTmoaPYpN5UP7ZGB/view?usp=sharing) |
| 12 | Product Details | No error message for decimal (1.5) or empty quantity, Add to cart does nothing | Low | [View](https://drive.google.com/file/d/10mqUYLqjTE_I-GweXhPGuxH87ZnRgClJ/view?usp=sharing) |
| 13 | Cart | Remove item (X) icon is not clearly visible | Low | [View](https://drive.google.com/file/d/1l7fYsSw5CQiSTHEKzWTVrjGV-ECDFPk7/view?usp=sharing) |
| 14 | Cart | No option to change quantity in the cart | Low | [View](https://drive.google.com/file/d/1fr9YKKHYBApJAuzi53CHuV4N-k0z8FpQ/view?usp=sharing) |
| 15 | Cart | Overall cart total is not displayed | Medium | [View](https://drive.google.com/file/d/11n4G21N0kEeGMQyPyFMqIQW0VNVFAE66/view?usp=sharing) |
| 16 | Contact Us | Form submits with only the email filled, other required fields are empty | Medium | [View](https://drive.google.com/file/d/1uyVtFBYNT_6sVQgdclvy07LxVXNiRk-S/view?usp=sharing) |
| 17 | Signup | Name field accepts numbers only, symbols only, spaces only and very long text | Medium | [View](https://drive.google.com/file/d/1IjcALDyxBDTAKRPeX0osfk8VyheQILSX/view?usp=sharing) |
| 18 | Signup | No show/hide option for the password field | Low | [View](https://drive.google.com/file/d/1uZ9hjs2fg-Yp4blPIsj7kC93Y7aXzmdS/view?usp=sharing) |
| 19 | Signup | Date of birth year list ends at 2021 | Low | [View](https://drive.google.com/file/d/1DsVfqFvCk-jQmI_2ComBwt3TES3RUMX5/view?usp=sharing) |
| 20 | Product Details | No error or not found page for a product ID that does not exist | Medium | [View](https://drive.google.com/file/d/1I47oQ76WABFZanPGQ4zWjQdvoK3wKXZH/view?usp=sharing) |

## Bug details

### Bug 1: No password validation: weak, spaces-only and very long passwords are accepted

**Page:** Signup | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1Ka56slc6FrNy71tCnMPBzrd4jPEZgWQ4/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page
2. Enter name and email
3. Enter a weak password (e.g. 123), only spaces, or a very long password
4. Submit

**Expected result:** Weak, spaces-only and very long passwords should be rejected with a message about password rules

**Actual result:** All of these passwords are accepted and the account proceeds

---

### Bug 2: Mobile number field accepts letters and very long numbers

**Page:** Signup | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1HZ6Qr0Pri4p_LDlLIuT1hXC-ttRVrWS3/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page
2. Go to the address section
3. Enter letters (e.g. abcde) or a very long number in Mobile Number
4. Submit

**Expected result:** Only digits with a valid length should be accepted; an error message should show

**Actual result:** Letters and very long numbers are accepted without any error

---

### Bug 3: Pincode (Zipcode) field accepts letters and very long numbers

**Page:** Signup | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1jky6_BYcMDmIWKKZYaPS0MvT__aRfuuF/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page
2. Go to the address section
3. Enter letters (e.g. abcde) or a very long number in Zipcode
4. Submit

**Expected result:** Only a valid numeric pincode should be accepted; an error message should show

**Actual result:** Letters and very long numbers are accepted without any error

---

### Bug 4: Hover overlay repeats price, name and Add to cart, and hides the product image

**Page:** Home | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1PFopRv01AqDvxvOebs14LLuQT4OLOnV6/view?usp=drive_link)

**Steps to reproduce**
1. Open Home page and scroll to Features Items
2. Note the product card already shows price, name and Add to cart below the image
3. Hover the mouse over a product (e.g. Blue Top)

**Expected result:** Product image should stay visible on hover, with at most a small extra action (e.g. quick view)

**Actual result:** An orange overlay covers the whole image and repeats the same price, name and Add to cart button. The product image cannot be seen while hovering

---

### Bug 5: Features Items grid has uneven spacing and some cards are missing or misaligned

**Page:** Home | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1aM19zv3_3wBgEibLKJYgaeMc8TOpxHPv/view?usp=sharing)

**Steps to reproduce**
1. Open the Home page in Chrome
2. Scroll to Features Items
3. Look at the product card grid

**Expected result:** Cards should be aligned in even rows with consistent spacing and no gaps

**Actual result:** Large empty spaces appear between cards and some cards look missing or out of place

---

### Bug 6: Some product images intermittently do not load (Home page and Products page)

**Page:** Home, Products | **Severity:** Low | **Screenshot:** Not available (intermittent)

**Steps to reproduce**
1. Open the Home page or the Products page
2. Refresh the page (F5) or search with an empty search box
3. Repeat a few times and check the product cards

**Expected result:** All product images should load every time

**Actual result:** Intermittent: sometimes about half of the product images do not show, leaving empty cards. On the next try all images load. Seen after page refresh on Home and after empty search on Products. Not reproducible every time

---

### Bug 7: No option to clear or reset search results

**Page:** Products | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1aofWma9nj4GpFLNk12ZL9bZpyoOCgf6C/view?usp=sharing)

**Steps to reproduce**
1. Open the Products page
2. Search for a product (e.g. top)
3. Look for a way to clear the search and see all products again

**Expected result:** A clear (X) button or a reset option should be available after searching

**Actual result:** No clear or reset option is shown. User has to manually delete the text and search again

---

### Bug 8: No "no results found" message when a search has no matching products

**Page:** Products | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1zsg7bI5Iy_e-0myHJdLobkDIivB_TNqp/view?usp=sharing)

**Steps to reproduce**
1. Open the Products page
2. Search for any term with no matching product, for example:
   - a non-existing name (xyzabc)
   - only symbols (@#$%)
   - a very long text (100+ characters)
   - only numbers (12345)
3. Click the search button

**Expected result:** A message like "No results found" should be shown for every search with no match

**Actual result:** A blank page loads with no message in all four cases, so the user cannot tell whether the search worked

---

### Bug 9: Kids > Dress category shows shorts and tops products

**Page:** Products | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1iUjBEfypwAgE6ytnqmmGVAXU5WshifJS/view?usp=sharing)

**Steps to reproduce**
1. Open the Products page
2. In the Category section click KIDS
3. Click Dress

**Expected result:** Only dresses should be listed under Kids > Dress

**Actual result:** Shorts and tops products are also listed under Kids > Dress

---

### Bug 10: Negative quantity (-999) is accepted and the cart shows a negative quantity and total

**Page:** Product Details, Cart | **Severity:** High | **Screenshot:** [View](https://drive.google.com/file/d/1GifNdJohFkbUVttL2ekpBXo21HnTcGjU/view?usp=sharing)

**Steps to reproduce**
1. Open Products and click View Product on any item
2. Enter -999 in the Quantity field
3. Click Add to cart
4. Open the Cart page

**Expected result:** Negative quantity should be rejected with an error message. Cart should never have a negative quantity or total

**Actual result:** Quantity -999 is accepted. Cart shows quantity -999 and a negative total price

---

### Bug 11: Quantity 0 is accepted and the item is added to the cart with quantity 0

**Page:** Product Details | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1taMODF1gHJb7lyVpNTmoaPYpN5UP7ZGB/view?usp=sharing)

**Steps to reproduce**
1. Open Products and click View Product on any item
2. Enter 0 in the Quantity field
3. Click Add to cart
4. Open the Cart page

**Expected result:** Quantity 0 should be rejected with an error message (minimum quantity is 1)

**Actual result:** Quantity 0 is accepted and Add to cart goes through. The item is added to the cart with quantity 0. No error message is shown

---

### Bug 12: No error message for decimal (1.5) or empty quantity, Add to cart does nothing

**Page:** Product Details | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/10mqUYLqjTE_I-GweXhPGuxH87ZnRgClJ/view?usp=sharing)

**Steps to reproduce**
1. Open Products and click View Product on any item
2. Enter 1.5 in the Quantity field (or delete the value so it is empty)
3. Click Add to cart

**Expected result:** An error message should explain the quantity is invalid (whole number, minimum 1)

**Actual result:** Nothing happens when Add to cart is clicked and no error message is shown, so the user does not know why

---

### Bug 13: Remove item (X) icon is not clearly visible

**Page:** Cart | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1l7fYsSw5CQiSTHEKzWTVrjGV-ECDFPk7/view?usp=sharing)

**Steps to reproduce**
1. Add a product to the cart
2. Open the Cart page
3. Look for the remove (X) icon on the product row

**Expected result:** The remove icon should be clearly visible so the user can find it easily

**Actual result:** The X mark is hard to see, so the user may not notice how to remove an item

---

### Bug 14: No option to change quantity in the cart

**Page:** Cart | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1fr9YKKHYBApJAuzi53CHuV4N-k0z8FpQ/view?usp=sharing)

**Steps to reproduce**
1. Add a product to the cart
2. Open the Cart page
3. Look for a way to change the quantity

**Expected result:** The user should be able to increase or decrease the quantity in the cart (+ / - or an editable field)

**Actual result:** No option to change the quantity. The user has to remove the item and add it again

---

### Bug 15: Overall cart total is not displayed

**Page:** Cart | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/11n4G21N0kEeGMQyPyFMqIQW0VNVFAE66/view?usp=sharing)

**Steps to reproduce**
1. Add two or more products to the cart
2. Open the Cart page
3. Check the total amount

**Expected result:** The cart should show the overall total of all products

**Actual result:** Only the total of each product row is shown. The overall total of the cart is not displayed

---

### Bug 16: Form submits with only the email filled, other required fields are empty

**Page:** Contact Us | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1uyVtFBYNT_6sVQgdclvy07LxVXNiRk-S/view?usp=sharing)

**Steps to reproduce**
1. Open the Contact Us page
2. Enter only an email address
3. Leave Name, Subject and Message empty
4. Click Submit

**Expected result:** The form should not submit, and an error should show for the empty required fields

**Actual result:** The form submits successfully with only the email entered

---

### Bug 17: Name field accepts numbers only, symbols only, spaces only and very long text

**Page:** Signup | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1IjcALDyxBDTAKRPeX0osfk8VyheQILSX/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page
2. Enter 12345, @#$%, only spaces, or 100+ characters in the Name field
3. Fill the other fields and submit

**Expected result:** Invalid names should be rejected with an error message

**Actual result:** All of these names are accepted

---

### Bug 18: No show/hide option for the password field

**Page:** Signup | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1uZ9hjs2fg-Yp4blPIsj7kC93Y7aXzmdS/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page
2. Type a password in the Password field
3. Look for an option to view the password

**Expected result:** A show/hide (eye) icon should let the user check the typed password

**Actual result:** The password is masked but there is no option to view it

---

### Bug 19: Date of birth year list ends at 2021

**Page:** Signup | **Severity:** Low | **Screenshot:** [View](https://drive.google.com/file/d/1DsVfqFvCk-jQmI_2ComBwt3TES3RUMX5/view?usp=sharing)

**Steps to reproduce**
1. Open Signup page and continue to the account information form
2. Open the Year dropdown in Date of Birth

**Expected result:** The year list should include the current year

**Actual result:** The list stops at 2021, so recent years cannot be selected

---

### Bug 20: No error or not found page for a product ID that does not exist

**Page:** Product Details | **Severity:** Medium | **Screenshot:** [View](https://drive.google.com/file/d/1I47oQ76WABFZanPGQ4zWjQdvoK3wKXZH/view?usp=sharing)

**Steps to reproduce**
1. Open any product details page
2. In the URL, change the product ID to a number that does not exist (e.g. 99999)
3. Press Enter

**Expected result:** An error or Product not found page should be shown

**Actual result:** A product details page opens with a product but no image is shown, instead of an error page
