Conditional formatting lets you **highlight data automatically** based on rules. This makes important values stand out and patterns easier to spot.

---

## 🧠 What Is Conditional Formatting?

It's a way to apply styles (colors, icons, bold, etc.) to cells **only if** they meet a condition.

Examples:

- Highlight values above a threshold
- Shade weekends or holidays
- Mark duplicates in a list
- Color-code progress levels

---

## 🧪 Common Rules

| Rule                        | What It Does                                |
|----------------------------|----------------------------------------------|
| `Greater than 1000`        | Highlights large numbers                     |
| `Text contains "Pending"`  | Colors specific status labels                |
| `Date is before today`     | Highlights past deadlines                    |
| `Duplicate values`         | Marks repeated entries                       |
| `Top 10 items`             | Highlights best-performing values            |

---

## 🎯 How to Apply Conditional Formatting

1. Select the range of cells  
2. Go to **Format → Conditional formatting**  
3. Choose a rule type (text, number, date, formula)  
4. Set the condition and style (fill color, bold, etc.)  
5. Apply and watch the changes

💡 Most tools let you stack multiple rules on one range.

---

## 🔧 Using Formulas

For advanced rules, you can use formulas like:

```plaintext
=MOD(ROW(),2)=0  → Shades every second row
=A1>AVERAGE($A$1:$A$10)  → Highlights above-average values
```
## ✅ What You Should Know After This Page

* How to highlight data dynamically based on conditions
* How to use built-in rules or write your own formula
* How conditional formatting improves data analysis

---

> Next: [Using Data Validation](./Data-Validation)  
> [← Back to Home](./Home)

