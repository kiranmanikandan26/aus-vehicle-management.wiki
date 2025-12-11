<h1 align="center" style="color:#FF6F61;">
🚗 Australian Vehicle Price Analysis (ds314)
</h1>

<p align="center" style="font-size:18px;">
Complete Data Cleaning • Visualisation • Statistical Analysis • Documentation  
</p>

<hr style="border: 1px solid #ddd;">

<!-- Dataset Summary Card -->
<div style="
    background:#1e1e1e; 
    padding:20px; 
    border-radius:12px;
    border:2px solid #FF6F61;
">
<h2 style="color:#FF6F61;">📘 Dataset Summary</h2>

<p style="color:#EAEAEA;">
📌 <b>Total Rows:</b> <font color="cyan">16,735</font><br>
📌 <b>Data Rows:</b> <font color="lightgreen">16,734</font><br>
📌 <b>Header Rows:</b> 1<br>
📌 <b>Total Columns:</b> <font color="orange">19 (A → S)</font><br>
</p>

<p style="color:#EAEAEA;">
This dataset contains Australian vehicle listings including brand, model, year, kilometres, engine details, body type, location, and price.  
Perfect for exploring real-world automotive pricing trends.
</p>
</div>

<hr style="border: 1px solid #444;">

<!-- Columns Table -->
<h2 style="color:#46C2CB;">📑 Column List (A → S)</h2>

<table>
<tr><th>Column</th><th>Name</th><th>Description</th></tr>
<tr><td>A</td><td>Brand</td><td>Manufacturer Name</td></tr>
<tr><td>B</td><td>Year</td><td>Manufacturing Year</td></tr>
<tr><td>C</td><td>Model</td><td>Model Name</td></tr>
<tr><td>D</td><td>Car/Suv</td><td>Vehicle Category</td></tr>
<tr><td>E</td><td>Title</td><td>Listing Title</td></tr>
<tr><td>F</td><td>UsedOrNew</td><td>New / Demo / Used</td></tr>
<tr><td>G</td><td>Transmission</td><td>Auto / Manual</td></tr>
<tr><td>H</td><td>Engine</td><td>Engine Size & Details</td></tr>
<tr><td>I</td><td>DriveType</td><td>FWD / RWD / AWD</td></tr>
<tr><td>J</td><td>FuelType</td><td>Petrol / Diesel / Hybrid</td></tr>
<tr><td>K</td><td>FuelConsumption</td><td>L/100km</td></tr>
<tr><td>L</td><td>Kilometres</td><td>Odometer Reading</td></tr>
<tr><td>M</td><td>ColourExtInt</td><td>Exterior & Interior Colour</td></tr>
<tr><td>N</td><td>Location</td><td>Dealer Location</td></tr>
<tr><td>O</td><td>CylindersinEngine</td><td>Cylinder Count</td></tr>
<tr><td>P</td><td>BodyType</td><td>SUV / Sedan / Hatchback</td></tr>
<tr><td>Q</td><td>Doors</td><td>Number of Doors</td></tr>
<tr><td>R</td><td>Seats</td><td>Seating Capacity</td></tr>
<tr><td>S</td><td>Price</td><td>Vehicle Price (AUD)</td></tr>
</table>

<hr style="border: 1px solid #444;">

<!-- Data Cleaning Section -->
<h2 style="color:#FFB200;">🧹 Data Cleaning Steps</h2>

<p>
The dataset required several cleaning steps to prepare it for analysis:
</p>

<ul>
<li>Removed commas and non-numeric characters from <b>Kilometres</b></li>
<li>Converted <b>Price</b> and <b>Kilometres</b> to numeric</li>
<li>Dropped NA rows in key variables</li>
<li>Prepared cleaned dataframe for visualisation and correlation analysis</li>
</ul>

<p><b>Cleaning Code:</b></p>

```r
df <- read_csv("Australian Vehicle Prices.csv") %>%
  mutate(
    Kilometres = str_replace_all(Kilometres, "[^0-9\\.]", "") %>% as.numeric(),
    Price = as.numeric(Price)
  ) %>%
  drop_na(Kilometres, Price)
