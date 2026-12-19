# Hdfc-Banking-Analysis

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3C8A,100:1E88E5&height=230&section=header&text=HDFC%20Bank%20Dashboard&fontColor=FFFFFF&fontSize=52&fontAlignY=38&desc=Analyze%20%E2%80%A2%20Track%20%E2%80%A2%20Grow&descAlignY=58&descSize=22" width="100%" />

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=1E88E5&center=true&vCenter=true&width=700&lines=Welcome+to+the+HDFC+Bank+Power+BI+Project;Deposits+vs+Targets+%7C+Loan+Portfolio+%7C+Branch+Performance;4+Interactive+Pages+%E2%80%A2+Star+Schema+%E2%80%A2+DAX+Measures;Together+for+a+Better+Tomorrow" alt="Typing animation" />
</a>

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-0B3C8A?style=for-the-badge&logo=powerbi&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-1E88E5?style=for-the-badge&logoColor=white)
![Pages](https://img.shields.io/badge/Report%20Pages-4-0B3C8A?style=for-the-badge)
![Branches](https://img.shields.io/badge/Branches-500-1E88E5?style=for-the-badge)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=About%20the%20Project&fontColor=FFFFFF&fontSize=26" width="100%" />

This Power BI project analyzes **deposits, loans and branch operations** of HDFC Bank across India. It turns raw banking data into a clean, interactive dashboard so that managers can quickly see how branches perform against their targets, how healthy the loan book is, and how customers transact.

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Dashboard%20Pages&fontColor=FFFFFF&fontSize=26" width="100%" />

| Page | What it shows |
|:--|:--|
| 🏠 **Home Page** | Navigation hub with buttons to every report page |
| 💰 **Deposit vs Target** | Total deposits, deposit target, achievement %, YoY growth, quarterly targets, product distribution, branch map and hierarchy table |
| 🏦 **Loan Portfolio** | Total loan book, accounts, EMI amount, NPA %, outstanding balance by product, by day, by city and region |
| 📍 **Branch Performance** | Total branches, transactions, average transaction, best branch, transactions by branch, month and type, scorecard with drill-down |

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Screenshots&fontColor=FFFFFF&fontSize=26" width="100%" />

> Create an `images` folder in the repository and save your dashboard screenshots with these names.

<div align="center">

### Home Page
<img src="images/home_page.png" width="90%" />

### Deposit vs Target
<img src="images/deposit_vs_target.png" width="90%" />

### Loan Portfolio
<img src="images/loan_portfolio.png" width="90%" />

### Branch Performance
<img src="images/branch_performance.png" width="90%" />

</div>

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Key%20KPIs&fontColor=FFFFFF&fontSize=26" width="100%" />

| Deposits | Loans | Branches |
|:--|:--|:--|
| Total Deposits | Total Loan Book | Total Branches |
| Deposit Target | Total Accounts | Total Transactions |
| Achievement % | Total EMI Amount | Average Transaction |
| YoY Deposit Growth % | NPA % | Best Performance Branch |

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Data%20Model&fontColor=FFFFFF&fontSize=26" width="100%" />

The model follows a **star schema** with fact tables connected to dimension tables.

| Type | Tables |
|:--|:--|
| ⭐ **Fact** | `FactTransactions`, `FactLoanRepayments`, `BranchDepositTargets` |
| 🔷 **Dimension** | `DimAccount`, `DimBranch`, `DimDate`, `DimMonth`, `DimProduct` |
| 🔑 **Helper** | `MonthKey` |

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Features&fontColor=FFFFFF&fontSize=26" width="100%" />

- 🎛️ Slicers for Financial Year, Quarter, Region, Zone, City, Branch and Product
- 🔽 Drill-down: **Region → Zone → City → Branch**
- 🗺️ Map visuals for branch network and city-wise balance
- 📈 Trend lines, bar charts, treemap and donut charts
- 🧭 Page navigation buttons and a **Clear all filters** button
- 🎨 Consistent blue banking theme across all pages

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=How%20to%20Use&fontColor=FFFFFF&fontSize=26" width="100%" />

1. Download or clone this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Click **Refresh** to load the latest data.
4. Start from the **Home Page** and explore using the slicers and buttons.

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B3C8A,100:1E88E5&height=60&section=header&text=Tools%20Used&fontColor=FFFFFF&fontSize=26" width="100%" />

![Power BI](https://img.shields.io/badge/Power%20BI-0B3C8A?style=flat-square&logo=powerbi&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-1E88E5?style=flat-square)
![Power Query](https://img.shields.io/badge/Power%20Query-0B3C8A?style=flat-square)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-1E88E5?style=flat-square)

---

<div align="center">

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&italic=true&size=18&duration=3000&pause=1000&color=1E88E5&center=true&vCenter=true&width=500&lines=Thanks+for+visiting!;Together+for+a+Better+Tomorrow" alt="Footer typing" />
</a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3C8A,100:1E88E5&height=120&section=footer" width="100%" />

</div>
