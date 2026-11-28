
## 📊 Dashboard Overview

Built with a unified, user-friendly navigation sidebar (**Views**) and a collapsible **Filter Panel**, this report analyzes **15,171 properties** in the Austin metropolitan area, providing stakeholders, buyers, and real estate analysts with actionable market intelligence.

### Key Highlights at a Glance
* **Total Properties Analyzed:** 15,171
* **Median Home Price:** $405K *(Average: $512,768 | Range: $5,500 – $13.5M)*
* **Median Living Area:** 1,975 SqFt *(Average: 2,210 SqFt)*
* **Median Lot Area:** 8,000 SqFt *(Average: 119,000 SqFt)*

---

## 🗂️ Dashboard Pages & Views

### 1. Summary View
Provides a high-level executive overview of the Austin real estate market:
* **KPI Cards:** Displays total property count alongside median, average, minimum, and maximum values for Home Price, Living Area (SqFt), and Lot Area (SqFt).
* **Inventory Breakdown:** Horizontal bar chart categorizing listings by property type (dominated by Single Family homes at 14,241 listings, followed by Condos and Townhouses).
* **Median vs. Average Price Comparison:** Combo chart highlighting price skew across property types (e.g., Vacant Land and MultiFamily).
* **Geographic Distribution:** Bubble map illustrating property density across Austin zip codes.
* **Historical Construction Trends:** Timeline distribution of available properties by build year (1900–2020).
* **Amenity Adoption:** 100% stacked bar chart comparing property availability across key amenities (Association, Cooling, Garage, Heating, Spa, View).

### 2. Location View
Focused on spatial analysis and price-band filtering across the greater Austin area:
* **Interactive Price Range Slicer:** Allows users to dynamically filter and highlight properties on the map between **$5,500 and $13,495,500**.
* **Geospatial Property Map:** Visualizes property concentration from Round Rock and Cedar Park in the north down to Buda and Kyle in the south, updating dynamically based on price and filter panel selections.

### 3. Schools View
Evaluates educational accessibility and school metrics across Austin postal codes:
* **School KPIs:** Tracks Average School Rating (**5.8**), Average School Size (**1,239.6**), Median Students Per Teacher (**14.8**), and average counts of Primary, Elementary, Middle, and High schools per listing.
* **Dynamic Legend Bubble Map:** Interactive map allowing users to toggle metrics between **School Rating**, **School Size**, and **Students Per Teacher** (categorized into Large, Medium, and Small class sizes).
* **Zip Code Deep-Dive:** 100% stacked bar chart displaying the distribution of school metrics by postal code, enabling cross-filtering on the map.

### 4. Features View
Examines how specific home characteristics and listing descriptions impact property valuation:
* **Feature Impact on Price:** Clustered column chart comparing median listing prices for homes with and without key amenities (HOA, Cooling, Garage, Heating, Spa, View).
* **Median Price by Numeric Attributes:** Dynamic bar chart with a trendline analyzing median home prices across selectable attributes (e.g., `# Appliances`).
* **Listing Description Keyword Analysis:** Ranked matrix showing the top 6 most frequently used words by listing agents across 7 distinct price brackets (from `< $251K` to `$2M+`).
* **AI Key Influencers Visual:** Machine learning-driven analysis identifying the top factors that drive listing prices higher (e.g., having > 4.5 bathrooms increases average listing price by **$1.09M**, followed by lot sizes > 23,522 SqFt at **+$726.2K**).

---

## 🛠️ Tools & Features Used

* **Power BI Desktop:** Data modeling, DAX calculations, and interactive report design.
* **AI Visuals:** *Key Influencers* visual for statistical price-driver analysis.
* **Interactive Navigation:** Custom icon-based page navigation (`Summary`, `Location`, `Schools`, `Features`) and bookmark-driven **Filter Panel**.
* **Geospatial Mapping:** Bing Maps / Azure Maps integration for zip-code and coordinate-level plotting.

