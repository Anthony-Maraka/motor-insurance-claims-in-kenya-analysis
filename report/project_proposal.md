# Project Proposal: Motor Insurance Claims and Profitability

*The dataset for this project is synthetic. I generate it myself in the notebook, and it doesn't describe any real insurer.*

## Industry
Insurance (motor insurance in Kenya)

## Three business problems I considered

**1. Customer groups that lose money**
Some groups cost more in claims than they pay in premium. This matters because a healthy overall profit can hide groups that lose money, which leads to unfair or poor pricing. I'd need customer, policy, premium and claims data. Comparing loss ratios by group would show where prices need to change.

**2. Customers not renewing**
Customers leave at renewal time. Keeping a customer costs much less than winning a new one. I'd need policy history, renewals, claims experience and premium changes. Analysis could show who is most likely to leave and why.

**3. Slow claims and possible fraud**
Some claims take too long to settle, and some may be fraudulent. Slow settlement upsets customers and fraud raises costs. I'd need claim dates, settlement dates, amounts and investigation results. Analysis could show where the delays and unusual claims are.

## The one I chose
**Problem 1: customer groups that lose money.** It has a clear business focus (profit), and I can investigate it properly with three simple linked tables: customers, policies and claims.
