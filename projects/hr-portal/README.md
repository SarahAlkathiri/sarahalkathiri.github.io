# HR portal: employee records, document alerts and labour-law calculators

![dashboard](preview.png)

My Excel HR system works well, but not everyone in a company opens Excel. So I turned the most used parts into a small web page that anyone can open from a link, on a laptop or a phone.

🌐 [Open the portal](https://sarahalkathiri.github.io/projects/hr-portal/) (sample company, made-up names)

## Two sides in one page
**For the company**
- **Dashboard:** headcount, Saudization rate, payroll, and how many documents are expired, due within 30 days or within 60 days. Plus a chart of each department split into Saudi / non-Saudi, and the nearest expiring documents.
- **Employee register:** add, edit, delete and search. Each employee has four expiry dates (Qiwa contract, work permit, iqama, medical insurance) and gets a status badge from the nearest one.
- **Leave register:** annual leave is taken off the balance automatically.

**For the employee**
- **End-of-service calculator:** half a month's pay for each of the first five years, a full month for each year after, and the resignation share (none under 2 years, a third up to 5, two thirds up to 10, full after 10). Articles 84 and 85 of the Saudi Labour Law.
- **Annual leave calculator:** 21 days, or 30 after five continuous years (Article 109).

## Privacy
I didn't want employee data sitting on a server, so everything is saved in the browser only. Nothing is sent anywhere. There's a backup button to copy the data and restore it on another device.

## What I'd add next
Accounts, so the company and its employees see the same records, and email reminders before a document expires. Both need a real backend, which is the next step.

The calculators give estimates for internal use. Special cases (like Article 80) aren't covered.

**Built with:** plain HTML, CSS and JavaScript, no libraries. Works in Arabic, right to left, light and dark mode.

---
Sarah Alkathiri · [Portfolio](https://sarahalkathiri.github.io)
