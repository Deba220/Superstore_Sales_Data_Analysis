
##  Key Findings

### Sales by Category
- **Technology**: Highest sales with strong profitability
- **Furniture**: Mixed performance - Tables show losses despite high sales
- **Office Supplies**: Steady, moderate returns

### Regional Analysis
- **South Region**: High sales ($2,236.70) but negative profit (-$61.69)
- **West Region**: Most profitable overall ($173.39 profit)
- **East Region**: Moderate performance with positive margins

### Hypothesis Testing Results
| Hypothesis | T-statistic | P-value | Result |
|------------|-------------|---------|--------|
| West vs East Region Sales | -0.643 | 0.573 | Not significant |
| Technology vs Office Supplies Profit | 2.677 | 0.071 | Marginally significant |

### Predictive Models
- **Linear Regression**: R² = -0.894, MSE = 181,149.08
- **Moving Averages**: 3-month and 6-month trends identified

## 💡 Business Recommendations
1. **Review South Region pricing strategy** - High sales but negative profits indicate excessive discounts
2. **Focus on Technology products** - Highest performing category
3. **Investigate Furniture Tables** - Identify cost optimization opportunities
4. **Use time series insights** - Align inventory with seasonal patterns

##  Getting Started

### Prerequisites
- Python 3.8+
- pip package manager

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/superstore-analytics.git
cd superstore-analytics

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook