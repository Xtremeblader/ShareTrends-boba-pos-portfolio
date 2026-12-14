# ShareTrends · Bubble tea point of sale

**Full-stack developer** · Four-person team · Texas A&M University · Fall 2026

Our team built a web app for a bubble tea shop. Customers customize drinks at a kiosk, cashiers take orders at the counter, and managers track ingredients and sales. I built the cashier workflow and connected it to the inventory database.

[Explore the customer kiosk ↗](https://squad-24-project-3.onrender.com/kiosk) · [My contributions](#my-contributions) · [Checkout architecture](#checkout-architecture)

![Customer kiosk showing Brown Sugar Milk Tea with tapioca pearls, a $7.49 subtotal and an $8.09 total after tax](https://github.com/user-attachments/assets/bc61b303-d99c-434a-a8f3-8ea97bec517b)

*Try the team’s kiosk as a guest.* Choose **Milk Series → Brown Sugar Milk Tea**, add tapioca pearls, and review the cart. You can see the total change without placing an order. The first visit may take a moment while Render starts the app.

## My contributions

| Area | What I built |
| --- | --- |
| Cashier interface | Built the register screen and migrated it to React. Cashiers can edit the cart and see the total change before charging the order. |
| Checkout and inventory | Connected the register to Express and PostgreSQL so a completed sale records each item and deducts the ingredients used. |
| Staff access | Integrated Google sign-in across the React client and Node.js backend. Employees with both roles can choose the cashier or manager view. |
| Order corrections | Added a five-minute cancellation window so cashiers can correct a recently submitted order. |

## Checkout architecture

If the register records a sale but the inventory update fails, the manager sees more stock than the shop has. I put the order, its line items, and the ingredient deductions in one PostgreSQL transaction so they succeed or roll back together.

| Step | Component | What happens |
| --- | --- | --- |
| 1 · Edit cart | React | Show a running total as the cashier changes the order. |
| 2 · Verify prices | Express | Recalculate the total using current menu prices so a stale browser tab cannot set the sale price. |
| 3 · Record sale | PostgreSQL | Save the order, add its line items, and deduct ingredients in a single transaction. |
| 4 · Return result | Express → React | Confirm the sale after the transaction commits. If a write fails, roll back the changes and report the error. |

**Built with** React, JavaScript, Vite, EJS, Node.js, Express, and PostgreSQL. Deployed on Render.

---

This portfolio documents my work on a team project. The application source code and development history remain private.
