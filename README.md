# Insights
Insights
import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline
from scipy import stats
from statsmodels.tsa.api import ExponentialSmoothing

sns.set_style ("darkgrid")
df = pd.read_excel("C:/Users/TsatsiLetsoara/Documents/Reports/Cecilia/Data Bundles Report.xlsx")
df.head
# Rename columns
df.columns = ["Drop", "Product", "May Amount", "May Units", "June Amount", "June Units","July Amount", "July Units", "August Amount", "August Units", "September Amount", "September Units", "October Amount", "October Units", "Novemberr Amount", "November Units" ]

# Drop unused column
df = df.drop(columns=["Drop"])

# Drop empty product rows
df = df.dropna(subset=["Product"])

# Ensure all numeric columns are properly converted
df[["May Amount", "May Units", "June Amount", "June Units", "July Amount", "July Units", "August Amount", "August Units", "September Amount", "September Units", "October Amount", "October Units", "November Amount", "November Units"]] = df[
    ["May Amount", "May Units", "June Amount", "June Units", "July Amount", "July Units", "August Amount", "August Units", "September Amount", "September Units", "October Amount", "October Units", "November Amount", "November Units"]
].apply(pd.to_numeric, errors="coerce")

# Optional: reset index
df = df.reset_index(drop=True)

# Set up the data
labels = df["Product"]
may = df["May Amount"]
june = df["June Amount"]
july = df["July Amount"]
august = df["August Amount"]

x = np.arange(len(labels))  # label locations
width = 0.2  # bar width

fig, ax = plt.subplots(figsize=(14, 7))

# Create the bars
bars1 = ax.bar(x - 1.5*width, may, width, label='May')
bars2 = ax.bar(x - 0.5*width, june, width, label='June')
bars3 = ax.bar(x + 0.7*width, july, width, label='July')
bars4 = ax.bar(x + 1.9*width, august, width, label='August')


# Add labels, title, and custom x-axis tick labels
ax.set_ylabel('Sales Amount')
ax.set_title('Daily average Sales Amount: May vs June vs July vs August')
ax.set_xticks(x)
ax.set_xticklabels(labels, rotation=45, ha='right')
ax.legend()

# Add value labels on top of bars
def add_labels(bars):
    for bar in bars:
        height = bar.get_height()
        ax.annotate(f'{height:,.0f}',
                    xy=(bar.get_x() + bar.get_width() / 2, height),
                    xytext=(0, 3),  # 3 points vertical offset
                    textcoords="offset points",
                    ha='center', va='bottom')

add_labels(bars1)
add_labels(bars2)
add_labels(bars3)
add_labels(bars4)

fig.tight_layout()
plt.show()

# Set up the data
labels = df["Product"]
may = df["May Units"]
june = df["June Units"]
july = df["July Units"]
august = df["August Units"]

x = np.arange(len(labels))  # label locations
width = 0.2  # bar width

fig, ax = plt.subplots(figsize=(14, 7))

# Create the bars
bars1 = ax.bar(x - 1.5*width, may, width, label='May')
bars2 = ax.bar(x - 0.5*width, june, width, label='June')
bars3 = ax.bar(x - 0.5*width, july, width, label='July')
bars4 = ax.bar(x + 0.7*width, august, width, label='August')

# Add labels, title, and custom x-axis tick labels
ax.set_ylabel('Units Sold')
ax.set_title('Daily average Units sold: May vs June')
ax.set_xticks(x)
ax.set_xticklabels(labels, rotation=45, ha='right')
ax.legend()

# Add value labels on top of bars
def add_labels(bars):
    for bar in bars:
        height = bar.get_height()
        ax.annotate(f'{height:,.0f}',
                    xy=(bar.get_x() + bar.get_width() / 2, height),
                    xytext=(0, 3),  # 3 points vertical offset
                    textcoords="offset points",
                    ha='center', va='bottom')

add_labels(bars1)
add_labels(bars2)
add_labels(bars3)
add_labels(bars4)

fig.tight_layout()
plt.show()

df_sheet2 = pd.read_excel("C:/Users/TsatsiLetsoara/Documents/Reports/Cecilia/Data Bundles Report.xlsx", sheet_name = 1)

df_sheet2.head(11)

df_sheet2.columns = ['Drop', 'Date', 'Vtype', 'Product', 'Face Value', 'Sum of QTY', 'Sum of Total Value']

df_sheet2 = df_sheet2.drop(columns=['Drop'])
df_sheet2 = df_sheet2.iloc[7:].reset_index(drop=True)
df_sheet2 = df_sheet2.iloc[:-1]
df_sheet2.columns = ['Date', 'Vtype', 'Product', 'Face Value', 'Sum of QTY', 'Sum of Total Value']
df_sheet2.head(101)


print(df_sheet2.columns)

df_sheet2.columns = df_sheet2.columns.str.strip()

df_reset = df_sheet2.reset_index()

#plt.plot(df_reset['Date'], df_reset['Sum of QTY'])

plt.figure(figsize=(10, 5))
plt.plot(df_sheet2['Date'], df_sheet2['Sum of QTY'], marker='o', color='blue')
plt.title("MyTown 5GB + 5GB (Anytime + Night Data) (Weekly) MTN Cellular Data Daily Quantity Sold")
plt.xlabel("Date")
plt.ylabel("Quantity")
plt.xticks(rotation=45)
plt.grid(True)
plt.tight_layout()
plt.show()

plt.figure(figsize=(10, 5))
plt.plot(df_sheet2['Date'], df_sheet2['Sum of Total Value'], marker='o', color='blue')
plt.title("MyTown 5GB + 5GB (Anytime + Night Data) (Weekly) MTN Cellular Data Turnover")
plt.xlabel("Date")
plt.ylabel("Amount")
plt.xticks(rotation=45)
plt.grid(True)
plt.tight_layout()
plt.show()

df_sheet3 = pd.read_excel("C:/Users/TsatsiLetsoara/Documents/Reports/Cecilia/Data Bundles Report.xlsx", sheet_name = 3)
