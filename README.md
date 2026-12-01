# AI Job Trends Analytics

## 1. บทนำ

This project analyzes labor-market trends associated with Artificial Intelligence and automation. It uses Microsoft Excel outputs to summarize the dataset, describe key numerical variables, visualize distributions, and assess a Pearson correlation. โครงงานนี้จัดทำเพื่อศึกษารูปแบบของตลาดงานในยุค AI จากข้อมูลจริงในไฟล์ Excel

## 2.วัตถุประสงค์
smart object
value Proposition

Artificial Intelligence (AI) and automation are playing an increasingly important role in the labor market, potentially changing work arrangements, workforce demand, and the risk that certain occupations may be replaced by automated systems. This project analyzes the AI Job Trends dataset to examine the characteristics and relationships among factors such as salary, required experience, job openings, remote work ratio, automation risk, and gender diversity. The findings provide an evidence-based foundation for exploratory analytics and the development and evaluation of data science models.

**คำอธิบายภาษาไทย:** ปัญญาประดิษฐ์และระบบอัตโนมัติมีบทบาทเพิ่มขึ้นในตลาดแรงงาน และอาจเปลี่ยนแปลงรูปแบบการทำงาน ความต้องการแรงงาน และความเสี่ยงที่บางอาชีพจะถูกทดแทน โครงงานนี้จึงวิเคราะห์ข้อมูล AI Job Trends เพื่อศึกษาลักษณะและความสัมพันธ์ของเงินเดือน ประสบการณ์ จำนวนตำแหน่งงาน สัดส่วนงานทางไกล ความเสี่ยงจากระบบอัตโนมัติ และความหลากหลายทางเพศ พร้อมใช้ผลเป็นพื้นฐานในการสร้างและประเมินแบบจำลอง Data Science

## 3.คำถามและ สมมุติฐาน

The source workbook contains **30,000 records and 13 attributes** in the `ai_job_trends_dataset` worksheet. Each row represents a job-market observation. The workbook also contains worksheets for a Power Query output, a data dictionary, graphs, correlation analysis, and descriptive statistics.

**Attributes:** `Job Title`, `Industry`, `Job Status`, `AI Impact Level`, `Median Salary (USD)`, `Required Education`, `Experience Required (Years)`, `Job Openings (2024)`, `Projected Openings (2030)`, `Remote Work Ratio (%)`, `Automation Risk (%)`, `Location`, `Gender Diversity (%)`

The dataset covers job identity and industry, current job-status direction, AI impact, salary, education and experience requirements, current and projected openings, remote-work ratio, automation risk, location, and gender diversity.

##4. แหล่งที่มาข้อมูล




## 5.Data Dictionary

| Attribute | Description | Data Type |
|---|---|---|
| Job Title | ชื่อตำแหน่งงาน | String / Nominal |
| Industry | ประเภทอุตสาหกรรมของตำแหน่งงาน | String / Nominal |
| Job Status | สถานะความต้องการของตำแหน่งงาน (เพิ่มขึ้น/ลดลง) | Categorical / Ordinal |
| AI Impact Level | ระดับผลกระทบของ AI ที่มีต่อตำแหน่งงาน (มาก/กลาง/น้อย) | Categorical / Ordinal |
| Median Salary (USD) | ค่ามัธยฐานของเงินเดือนสำหรับตำแหน่งงาน | Float / Ratio |
| Required Education | ระดับการศึกษาที่ตำแหน่งงานต้องการ | Categorical / Ordinal |
| Experience Required (Years) | จำนวนปีประสบการณ์ทำงานที่ต้องการ | Integer / Ratio |
| Job Openings (2024) | จำนวนตำแหน่งงานที่เปิดรับในปี 2024 | Integer / Ratio |
| Projected Openings (2030) | จำนวนตำแหน่งงานที่คาดว่าจะเปิดรับในปี 2030 | Integer / Ratio |
| Remote Work Ratio (%) | สัดส่วนของงานที่สามารถทำงานแบบ Remote ได้ | Float / Ratio |
| Automation Risk (%) | เปอร์เซ็นต์ความเสี่ยงที่งานจะถูกระบบอัตโนมัติหรือ AI เข้ามาทดแทน | Float / Ratio |
| Location | ประเทศที่ตั้งของตำแหน่งงาน | String / Nominal |
| Gender Diversity (%) | สัดส่วนความหลากหลายทางเพศของบุคลากรในตำแหน่งงาน | Float / Ratio |

## 6.Exploratory Data Analysis (EDA)

The following values were recalculated from the `ai_job_trends_dataset` worksheet and agree with the workbook's descriptive-statistics content.

| Attribute | Mean | Median | Mode | Std. Dev. | Min | Q1 | Q3 | Max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Remote Work Ratio (%) | 49.84 | 49.57 | 17.04, 65.81 | 28.97 | 0.00 | 24.57 | 75.10 | 100.00 |
| Automation Risk (%) | 50.15 | 50.02 | 78.62 | 28.75 | 0.00 | 25.40 | 75.03 | 99.99 |
| Gender Diversity (%) | 49.98 | 49.89 | 54.35, 79.85 | 17.27 | 20.00 | 35.07 | 64.91 | 80.00 |

- **Remote Work Ratio (%):** The mean is 49.84% and the median is 49.57%. Values extend from 0% to 100%, showing substantial variation in remote-work availability.
- **Automation Risk (%):** The mean is 50.15% and the median is 50.02%. The wide interquartile range (25.40%–75.03%) indicates that risk levels vary considerably across observations.
- **Gender Diversity (%):** The mean is 49.98% and the median is 49.89%. Values range from 20.00% to 80.00%.

Generated histograms and boxplots are stored in [`images/`](images/).

## 7.Data cleaning process

The workbook analyzes **Projected Openings (2030)** and **Gender Diversity (%)**. The Pearson correlation coefficient is **0.009539**. This is a very weak positive linear relationship, effectively close to no linear relationship in this dataset. An increase in projected openings should therefore not be interpreted as evidence of a meaningful change in gender diversity.

## 8.สรุปผลวิเคราะห์

1. Remote-work availability varies across almost the entire possible range (0%–100%), so a single overall average does not represent every job observation well.
2. Automation risk is also widely dispersed, with the middle 50% of observations ranging from 25.40% to 75.03%. This supports analyzing risk at a more detailed job or industry level in future work.
3. Projected openings and gender diversity have a Pearson correlation of only 0.009539; the workbook provides no evidence of a meaningful linear association between these two variables.
4. Gender diversity is centered close to 50% (mean 49.98%, median 49.89%), while individual observations still span from 20.00% to 80.00%.

## 9.สรุปความสัมพันธ์

- Microsoft Excel
- Power Query (represented by the `Query` worksheet in the submitted workbook)
- Python for verification and reproducible chart generation
- GitHub for version control and project submission

## 10.บทสรุป

```text
AI-Job-Trends-Analytics/
├── README.md                         # Main project report
├── data/
│   └── ai_job_trends_dataset.xlsx   # Original submitted workbook (renamed copy)
├── images/                           # Histograms and boxplots
└── analysis/
    └── Analytics_Summary.md          # Concise analytical results
```
## Recommendation



