# Week 3 Assignment – Python Discount Calculator

## 📌 Description
This assignment implements a Python function named `calculate_discount(price, discount_percent)` that calculates the final price of an item after applying a discount.  
If the discount is **20% or higher**, the discount is applied. Otherwise, the original price is returned.

The program:
1. Prompts the user to enter the **original price**.
2. Prompts the user to enter the **discount percentage**.
3. Displays the **final price** after applying the discount, or the **original price** if no discount was applied.

---

## 📜 Function Definition
```python
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        discount_amount = (discount_percent / 100) * price
        final_price = price - discount_amount
        return final_price
    else:
        return price
