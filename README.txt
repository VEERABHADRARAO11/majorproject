================================================================================
PROJECT: I.N.D.R.A. - Intelligent Network Data ROI Analytics
================================================================================

ENHANCED PROTOTYPE - Data Analytics Internship Project
--------------------------------------------------------------------

DESCRIPTION:
INDRA is an advanced marketing campaign analytics platform that provides 
real-time insights into campaign performance and ROI.  Currency support is
built in with Indian Rupee (₹) set as the default symbol, and other symbols
($, €, £, ¥) can be selected. Named after the king of 
the gods in Hindu mythology, INDRA delivers intelligent, comprehensive analytics 
with precision and elegance. This enhanced prototype demonstrates full-stack
data analytics skills including database integration, API development, and
interactive visualizations.

================================================================================
KEY FEATURES - ENHANCED PROTOTYPE:
================================================================================

1. Campaign Analysis (A.I. Powered):
   - Click-Through Rate (CTR %): Measures engagement effectiveness
   - Conversion Rate (%): Tracks sales effectiveness  
   - Return on Investment (ROI %): Calculates financial success
   - Customer Acquisition Cost (CAC): Measures cost efficiency
   - Return on Ad Spend (ROAS): Revenue generated per dollar spent

2. Database Integration (SQLite):
   - Persistent campaign storage
   - Campaign history management
   - CRUD operations (Create, Read, Update, Delete)

3. Advanced A/B Testing & Statistics:
   - Statistical significance calculation (Chi-Square test)
   - Confidence intervals (95%)
   - Lift analysis (CTR, Conversion, ROI)
   - Winner declaration and recommendations

4. Multi-Channel Analytics:
   - Side-by-side campaign comparison
   - Aggregate statistics (avg CTR, avg ROI, etc.)
   - Channel-wise performance ranking (ROI, CAC)
   - Revenue share visualization

5. Analytics Dashboard:
   - Real-time statistics overview
   - Visual charts: ROI by Channel, CAC by Channel, Revenue Share
   - Automated AI-driven recommendations
   - Top performing campaigns
   - Recent campaigns list

6. Reporting & Export:
   - CSV export for all campaigns
   - Export selected campaigns to CSV
   - Detailed HTML Report generation
   - Professional PDF Report generation
   - Comparison PDF Reports

7. Data Import & Management:
   - Bulk import from CSV and Excel (.xlsx) files
   - Downloadable data templates
   - Automatic column mapping for flexible imports

8. User Experience Enhancements:
   - Interactive guided tour (Shepherd.js) for new users
   - Dark/Light mode theme toggle
   - Customizable currency symbols (default ₹) and chart colors

================================================================================
USER INTERFACE:
================================================================================

- Premium dark/light theme with glassmorphism design
- Real-time input validation  
- Interactive progress bars for metrics
- Dashboard with key metrics cards
- Campaign history with selection for comparison
- Side-by-side campaign comparison view
- Responsive design for all devices
- Smooth animations and transitions

================================================================================
PROJECT STRUCTURE:
================================================================================

d:\major project\
├── app.py                    # Flask backend with all API endpoints
├── requirements.txt          # Python dependencies
├── TODO.md                   # Development progress tracker
├── README.txt                # This file
└── frontend/
    ├── index.html            # Main UI with all sections
    ├── script.js            # Frontend logic (700+ lines)
    └── style.css            # Enhanced styling (500+ lines)

================================================================================
TECHNICAL STACK:
================================================================================

Backend:
  - Flask: Web framework for API endpoints
  - SQLAlchemy: ORM for database operations
  - SQLite: Lightweight database
  - Pandas & NumPy: Data analysis
  - SciPy: Statistical analysis (Chi-Square, Confidence Intervals)
  - Matplotlib: Server-side chart generation
  - ReportLab: PDF report generation

Frontend:
  - HTML5: Semantic markup
  - CSS3: Modern styling with glassmorphism
  - JavaScript (Vanilla): DOM manipulation, fetch API
  - Chart.js: Interactive visualizations
  - Font Awesome 6.4: Icon library
  - Shepherd.js: User onboarding tour
  - Google Fonts (Manrope): Typography

================================================================================
INSTALLATION & SETUP:
================================================================================

Requirements:
  - Python 3.x installed

1. Navigate to project directory:
   cd d:\major project

2. Install all required dependencies:
   pip install -r requirements.txt

3. Run INDRA:
   python app.py
   > **First-time setup / clearing history:**
   > If you want to start with a clean slate (no previous campaign data),
   > delete the database file located at `instance/indra_campaigns.db` or call
   > the reset endpoint after the server is running:
   >
   > ```bash
   > curl -X POST http://127.0.0.1:5000/admin/reset-db
   > ```
   >
   > This will recreate an empty database and is useful when developing the
   > prototype for the first time.
   >
   > **Git history cleanup (optional):**
   > To present the code as a fresh prototype, remove existing Git metadata and
   > reinitialize the repository:
   > ```bash
   > rm -rf .git
   > git init
   > git add .
   > git commit -m "Initial prototype commit"
   > ```
   > This clears previous commits and starts you with a clean history.
4. Access INDRA Analytics Platform (default currency is INR ₹):
   http://127.0.0.1:5000

================================================================================
HOW TO USE:
================================================================================

1. ANALYZE A CAMPAIGN:
   - Enter campaign name (optional)
   - Select Channel (Facebook, Google Ads, etc.)
   - Input: Impressions, Clicks, Conversions, Revenue, Cost
   - (Optional) Enter A/B Test details: Variant Name, Group ID, Sample Size
   - Click "Analyze Campaign"
   - View CTR, Conversion Rate, and ROI metrics

2. SAVE CAMPAIGN:
   - After analysis, click "Save Campaign"
   - Campaign is stored in database

3. VIEW DASHBOARD:
   - Click "Dashboard" button in header
   - View total campaigns, revenue, costs, profits
   - See top performing and recent campaigns

4. CAMPAIGN HISTORY:
   - Click "History" button in header
   - View all saved campaigns
   - Select multiple campaigns for comparison
   - Load or delete individual campaigns

5. COMPARE CAMPAIGNS:
   - Select 2+ campaigns in History
   - Click "Compare Selected"
   - View side-by-side comparison
   - See aggregate statistics

6. EXPORT DATA:
   - In History, click "Export All CSV"
   - Download campaign data as CSV file

7. GENERATE REPORTS:
   - After analysis, click "Report" to generate a PDF summary
   - In History, select campaigns and click "Compare" -> "Export PDF"

8. IMPORT CAMPAIGNS:
   - In the Input section, click "Choose File"
   - Select a CSV or Excel file with campaign data
   - Campaigns are automatically saved to the database
   - Click "Template" to download a sample file format

9. CUSTOMIZE SETTINGS:
   - Click the "Settings" (Cog) icon in the header
   - Change Currency Symbol (₹ default, options include $, €, £, ¥) and Chart Colors
   - Selected symbol is used throughout the UI, reports, and exports

================================================================================
API ENDPOINTS:
================================================================================

POST /analyze
  Input: { impressions, clicks, conversions, revenue, cost }
  Output: { "CTR (%)", "Conversion Rate (%)", "ROI (%)" }

POST /save-campaign
  Input: { name, impressions, clicks, conversions, revenue, cost }
  Output: { success, campaign: {...} }

GET /campaigns
  Output: { success, campaigns: [...] }

GET /campaigns/<id>
  Output: { success, campaign: {...} }

DELETE /campaigns/<id>
  Output: { success, message }

POST /campaigns/compare
  Input: { campaign_ids: [...] }
  Output: { success, comparison: {...} }

POST /ab-test/analyze
  Input: { test_group: "string" }
  Output: { success, results: [ { statistical_test, lift, winner... } ] }

POST /export/csv
  Input: { campaign_ids: [...] } (optional - exports all if empty)
  Output: CSV file download

POST /export/selected-csv
  Input: { campaign_ids: [...] }
  Output: CSV file download

GET /dashboard/stats
  Output: { success, stats: {...} }

GET /dashboard/analytics
  Output: { success, charts: {...}, recommendations: [...] }

GET /channels
  Output: { success, channels: [...] }

GET /channels/<channel_name>
  Output: { success, channel_stats: {...} }

POST /channels/comparison
  Input: { channels: [...] }
  Output: { success, ranked_by_roi: [...] }

POST /generate-pdf-report
  Input: { name, metrics... }
  Output: PDF file download

POST /generate-report-image
  Input: { revenue, cost }
  Output: PNG image

POST /generate-comparison-chart
  Input: { campaign_ids: [...] }
  Output: PNG image

POST /import/campaigns
  Input: Multipart file (CSV or Excel)
  Output: { success, message, imported: count, errors: [...] }

GET /import/template
  Output: CSV template file download

================================================================================
SKILLS DEMONSTRATED:
================================================================================

This project showcases the following Data Analytics skills:

✓ Python Programming
✓ Flask Web Development
✓ SQL Database Design & Management
✓ RESTful API Development
✓ Data Processing with Pandas/NumPy
✓ Data Visualization
✓ Frontend Development (HTML/CSS/JS)
✓ User Interface Design
✓ File Export Functionality
✓ Error Handling & Validation

================================================================================
FUTURE ENHANCEMENTS (Optional):
================================================================================

- Time Series Analytics: Historical trend analysis
- Authentication: User login/registration
- A.I. Optimization: ML-powered recommendations
- Cloud Database: PostgreSQL/MySQL migration

================================================================================

This prototype represents a complete Data Analytics internship project 
demonstrating full-stack development skills with Python.

INDRA: The King of Analytics ⚡
