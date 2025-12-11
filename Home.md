<h1>🏁 Australian Vehicle Price Analysis – Wiki Home</h1>

<p>
Welcome to the documentation for the <b>Australian Vehicle Prices Analysis Project (ds314)</b>.
This Wiki provides an overview of the dataset, workflow, visualisations, statistical findings,
and how to reproduce the analysis.
</p>

<hr>

<h2 style="color:#FF6F61;">📘 1. Project Overview</h2>

<div style="background:#FFF4F2; border-left:4px solid #FF6F61; padding:12px; border-radius:6px;">

  <p><b>Research Question:</b><br>
  <i>“Is there a correlation between vehicle Kilometres and Price?”</i></p>

  <p>
  This project investigates how vehicle usage (measured in kilometres) affects resale value
  in the Australian market. We use real vehicle listings to:
  </p>

  <ul>
    <li>Clean and prepare the dataset</li>
    <li>Visualise the relationship between Kilometres and Price</li>
    <li>Run correlation tests (Pearson and Spearman)</li>
    <li>Interpret and document the results</li>
  </ul>

</div>

<h2 style="color:#FF6F61;">🔍 Research Question</h2>

<div style="background:#FFF4F2; border-left:4px solid #FF6F61; padding:14px; border-radius:6px; margin-bottom:10px;">

<p style="font-size:16px; margin:0;">
<b>Research Question (RQ):</b><br>
<i>“Is there a correlation between vehicle Kilometres and Price?”</i>
</p>

<p style="margin-top:10px;">
This question investigates whether vehicle usage, measured through odometer readings, 
has a statistically significant relationship with resale value in the Australian automotive market.
Understanding this relationship helps reveal real pricing trends and buyer behaviour.
</p>


<hr>

<h2 style="color:#FFB200;">📊 2. Dataset Summary</h2>

<div style="background:#FFF8E6; border-left:4px solid #FFB200; padding:12px; border-radius:6px;">

  <p><b>Dataset:</b> Australian Vehicle Prices (ds314)</p>
  <p><b>Total rows:</b> 16,735 (including header row)</p>
  <p><b>Data rows:</b> 16,734</p>
  <p><b>Total columns:</b> 19 (A–S)</p>

  <p>
  Each row represents a single vehicle listing with attributes such as brand, model, year,
  kilometres, fuel type, body type, and price.
  </p>

</div>

<hr>

<h2 style="color:#46C2CB;">📑 3. Column Dictionary (A–S)</h2>

<div style="background:#E8F8FF; border-left:4px solid #46C2CB; padding:12px; border-radius:6px;">

  <table>
    <tr>
      <th>Column</th>
      <th>Field</th>
      <th>Description</th>
    </tr>
    <tr><td>A</td><td>Brand</td><td>Manufacturer / Make</td></tr>
    <tr><td>B</td><td>Year</td><td>Year of manufacture</td></tr>
    <tr><td>C</td><td>Model</td><td>Vehicle model name</td></tr>
    <tr><td>D</td><td>Car/Suv</td><td>Vehicle category</td></tr>
    <tr><td>E</td><td>Title</td><td>Listing title</td></tr>
    <tr><td>F</td><td>UsedOrNew</td><td>New / Demo / Used flag</td></tr>
    <tr><td>G</td><td>Transmission</td><td>Automatic / Manual</td></tr>
    <tr><td>H</td><td>Engine</td><td>Engine size and description</td></tr>
    <tr><td>I</td><td>DriveType</td><td>FWD / RWD / AWD</td></tr>
    <tr><td>J</td><td>FuelType</td><td>Petrol / Diesel / Hybrid etc.</td></tr>
    <tr><td>K</td><td>FuelConsumption</td><td>Fuel usage (L / 100 km)</td></tr>
    <tr><td>L</td><td>Kilometres</td><td>Odometer reading (numeric)</td></tr>
    <tr><td>M</td><td>ColourExtInt</td><td>Exterior / interior colours</td></tr>
    <tr><td>N</td><td>Location</td><td>Seller / dealer location</td></tr>
    <tr><td>O</td><td>CylindersinEngine</td><td>Number of cylinders</td></tr>
    <tr><td>P</td><td>BodyType</td><td>Body style (SUV, Sedan, Hatch…)</td></tr>
    <tr><td>Q</td><td>Doors</td><td>Number of doors</td></tr>
    <tr><td>R</td><td>Seats</td><td>Seating capacity</td></tr>
    <tr><td>S</td><td>Price</td><td>Vehicle price (AUD)</td></tr>
  </table>

</div>

<hr>

<h2 style="color:#B980F0;">🔧 4. Data Cleaning Workflow</h2>

<div style="background:#F5EDFF; border-left:4px solid #B980F0; padding:12px; border-radius:6px;">

  <p>The raw dataset required several preprocessing steps:</p>

  <ul>
    <li>Removing commas and non-numeric characters from <b>Kilometres</b></li>
    <li>Converting <b>Kilometres</b> and <b>Price</b> to numeric</li>
    <li>Dropping rows with missing values in these key fields</li>
  </ul>

  <p><b>R code used for cleaning:</b></p>

  <pre><code>df &lt;- read_csv("Australian Vehicle Prices.csv") %&gt;%
  mutate(
    Kilometres = str_replace_all(Kilometres, "[^0-9\\.]", "") %&gt;% as.numeric(),
    Price = as.numeric(Price)
  ) %&gt;%
  drop_na(Kilometres, Price)</code></pre>

</div>

<hr>

<h2 style="color:#FFB200;">📉 5. Visualisations</h2>

<div style="background:#FFF8E6; border-left:4px solid #FFB200; padding:12px; border-radius:6px;">

  <h3>Scatterplot: Kilometres vs Price</h3>
  <p>
  This visual shows the relationship between vehicle usage and resale price. A regression line
  is added to highlight the overall downward trend.
  </p>
  <p><code>km-price-scatter.png</code></p>

  <h3>Histogram: Distribution of Kilometres</h3>
  <p>
  This plot shows how vehicle mileage is distributed across the dataset, helping to identify
  common ranges and outliers.
  </p>
  <p><code>km-histogram.png</code></p>

</div>

<hr>

<h2 style="color:#E94560;">📈 6. Statistical Findings</h2>

<div style="background:#FFECEC; border-left:4px solid #E94560; padding:12px; border-radius:6px;">

  <p><b>Pearson Correlation (Kilometres vs Price)</b></p>
  <ul>
    <li>Correlation coefficient (r): approximately <b>-0.3989</b></li>
    <li>p-value: <b>&lt; 2.2e-16</b></li>
    <li>Conclusion: statistically significant, moderate negative correlation</li>
  </ul>

  <p>
  Interpretation: as kilometres increase, the vehicle price tends to decrease. This confirms
  that mileage is an important factor in Australian used-vehicle pricing.
  </p>

  <p><b>Spearman Correlation</b> was also calculated to confirm the monotonic trend using ranked data.</p>

  <p>Results are stored in: <code>correlation-results.csv</code></p>

</div>

<hr>

<h2 style="color:#00A884;">🧪 7. How to Reproduce the Analysis</h2>

<div style="background:#E9FFF6; border-left:4px solid #00A884; padding:12px; border-radius:6px;">

  <p><b>Requirements:</b></p>
  <ul>
    <li>R (and optionally RStudio)</li>
    <li><code>tidyverse</code> package installed</li>
    <li>Access to <code>Australian Vehicle Prices.csv</code></li>
  </ul>

  <p><b>Steps:</b></p>
  <ol>
    <li>Install required packages in R:</li>
  </ol>

  <pre><code>install.packages("tidyverse")</code></pre>

  <ol start="2">
    <li>Open <code>visualisation-analysis.R</code> in RStudio</li>
    <li>Make sure the CSV file is in the same directory</li>
    <li>Run the script to:
      <ul>
        <li>Clean the dataset</li>
        <li>Generate the scatterplot and histogram</li>
        <li>Compute Pearson &amp; Spearman correlations</li>
        <li>Save outputs to <code>km-price-scatter.png</code>, <code>km-histogram.png</code>, and <code>correlation-results.csv</code></li>
      </ul>
    </li>
  </ol>

</div>

<hr>

<h2 style="color:#4CB9E7;">📂 8. Project Files</h2>

<div style="background:#E8F8FF; border-left:4px solid #4CB9E7; padding:12px; border-radius:6px;">

  <table>
    <tr>
      <th>File</th>
      <th>Description</th>
    </tr>
    <tr>
      <td><code>visualisation-analysis.R</code></td>
      <td>Main R script for cleaning, visualisation and correlation analysis</td>
    </tr>
    <tr>
      <td><code>km-price-scatter.png</code></td>
      <td>Scatterplot of Kilometres vs Price</td>
    </tr>
    <tr>
      <td><code>km-histogram.png</code></td>
      <td>Histogram of Kilometres</td>
    </tr>
    <tr>
      <td><code>correlation-results.csv</code></td>
      <td>Saved results of Pearson and Spearman correlation tests</td>
    </tr>
    <tr>
      <td><code>Australian Vehicle Prices.csv</code></td>
      <td>Original dataset used for analysis</td>
    </tr>
  </table>

</div>

<hr>

<h2 style="color:#7E57C2;">👥 9. Contributors</h2>

<div style="background:#F3EDFF; border-left:4px solid #7E57C2; padding:12px; border-radius:6px;">

  <ul>
    <li><b>Kiran Manikandan</b> – Core analysis, scripting, and repository setup</li>
    <li><b>Venu Pinnapureddy</b> – Data cleaning, debugging, documentation (README & Wiki)</li>
    <li><b>Additional Group Collaborators</b> – Assisted with discussions, idea development,project refinement and participation throughout the project</li>
    
</ul>


</div>

<hr>

<h2 style="color:#F97373;">🔗 10. Dataset Source</h2>

<div style="background:#FFECEC; border-left:4px solid #F97373; padding:12px; border-radius:6px;">

  <p>
    Original dataset available on Kaggle:<br>
    <a href="https://www.kaggle.com/datasets/nelgiriyewithana/australian-vehicle-prices">
      https://www.kaggle.com/datasets/nelgiriyewithana/australian-vehicle-prices
    </a>
  </p>

</div>

<hr>

<p><i>This Wiki page documents the core logic and results of the Australian Vehicle Price Analysis project for academic and reference purposes.</i></p>
