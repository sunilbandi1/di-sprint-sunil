CAUVERY HANDLOOM SAREES — WHOLESALE ORDER FLOW ANALYSIS

Live Dashboard: https://sunilbandi1.github.io/di-sprint-sunil/

1. What Is Happening Right Now
Cauvery Handloom Sarees in Mysuru supplies 30 retail shops across Karnataka, and wholesale orders take an average of 14.0 days to reach the stores. Because of these delays, shop owners have started looking at faster suppliers. When we reviewed the last 10 orders, we found that the 3.0 days spent weaving missing sarees is not the real issue. Instead, 7.5 days (more than half the total time) is spent waiting between steps—mostly calling around to check stock across three separate Mysuru godowns (2.5 days) and letting batches sit in queues for looms, quality checks, and billing (4.0 days).

2. What Is Included in This Repo
- index.html: An interactive dashboard comparing the current 14.0-day process against the redesigned 6.0-day workflow. You can test different order scenarios from the top-right dropdown and adjust shop volume, staff rates, and order values using the sliders.
- vsm_data.csv: The stage-by-stage timing data for both the current and proposed workflows.
- pitch.pdf: A 3-slide summary covering the bottleneck, the operational fixes, and the financial impact.

3. Stage-by-Stage Time Comparison
1. Order received & checked: 0.5 days now (0.5d work, 0.0d wait) -> 0.1 days after (0.1d work, 0.0d wait) | Saved: 0.4 days via standard WhatsApp/Form SKU intake.
2. Stock check across 3 godowns: 2.5 days now (0.5d work, 2.0d wait) -> 0.0 days after (0.0d work, 0.0d wait) | Saved: 2.5 days using one shared daily stock sheet.
3. Weaving of missing items: 4.5 days now (3.0d work, 1.5d wait) -> 3.5 days after (3.0d work, 0.5d wait) | Saved: 1.0 day through instant digital loom job cards, keeping full weaving time untouched.
4. Quality check: 2.5 days now (0.5d work, 2.0d wait) -> 0.5 days after (0.3d work, 0.2d wait) | Saved: 2.0 days via loom-end phone photo checks and rolling sign-off.
5. Packing & invoice: 1.5 days now (0.5d work, 1.0d wait) -> 0.4 days after (0.2d work, 0.2d wait) | Saved: 1.1 days by packing ready stock immediately and automating GST bills.
6. Dispatch to shop: 2.5 days now (1.5d work, 1.0d wait) -> 1.5 days after (1.0d work, 0.5d wait) | Saved: 1.0 day by pre-booking parcel pickup when packing starts.

Total Lead Time: Drops from 14.0 days (6.5d work + 7.5d wait) to 6.0 days (4.6d work + 1.4d wait)—an 8.0-day reduction (57.1% faster).

4. Expected Impact (Worked Math)
Using illustrative baseline numbers of 30 shops ordering twice a month (60 orders/month), an 8-hour workday, ₹250/hour staff cost, ₹60,000 average wholesale order at 25% net margin, 4 shops retained from leaving, and ₹3,000/month for basic cloud/messaging tools:
- Order-Days Unlocked: 60 orders x 8.0 days saved = 480 order-days freed up per month.
- Staff Hours Saved: Non-weaving admin work drops from 3.5 days to 1.6 days per order (1.9 days x 8 hrs = 15.2 hours saved per order). Across 60 orders, that saves 912 staff hours per month.
- Financial Estimate: 912 hours x ₹250/hr = ₹2,28,000/month in freed staff capacity, plus ₹1,20,000/month in retained margin from keeping 4 shops (4 shops x 2 orders x ₹60,000 x 25%), minus ₹3,000/month tool cost = roughly ₹3,45,000/month (₹41.40 Lakh/year).

5. How to Run Locally or Online
Open the Live Dashboard link at the top in any browser, or double-click index.html locally. Click any step card in the Value Stream Map to inspect the change, switch scenarios in the top-right dropdown to check edge cases (like 100% in-stock orders), and move the sliders to test different assumptions.

6. Tools Used
Built with standard HTML, CSS, JavaScript, and Chart.js. Gemini is used to help structure the workflow math, generate the dashboard code, and format the pitch deck.
