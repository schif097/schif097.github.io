---
layout: default
title: Sydney Schiffner Portfolio

---

<nav class="section-nav" markdown="1">
[About Me](#about-me)
[Past GIS Projects](#past-gis-projects)
[Current Research Projects](#current-research-projects)
[Software Skills](#software-skills)
[Relevant Coursework](#relevant-coursework)
[Service](#service)
[Website Profiles and Contact Information](#website-profiles-and-contact-information)
[Photos in the Field!](#photos-in-the-field)
</nav>

---

# About Me

<img align = "right" src="images/ProfPicFlowers1.jpg" style=" width: 30%;">
Wecome to my website! My name is Sydney Schiffner and I'm currently working as a Researcher in the Smith Lab at the University of Minnesota managing a breeding program for a perennial oilseed called silflower (*Silphium integrifolium* Michx). In my free time I'm also pursuing a PhD in Applied Plant Sciences on the Agronomy/Agroecology track, where we're attempting to determine optimal winter survival conditions for the winter annual, winter barley (*Hordeum vulgare*). To learn more skills in analysis and data science I'm also in the professional Master's of Geographic Information Sciences program (MGIS). While being a part of the MGIS program I've been able to perform mapping projects examining agricultural and weather data pertaining to the survivability of the system I'm studying for my PhD. Please see my work below, and if you have any inquiries, feel free to contact me ([schif097@umn.edu](mailto:schif097@umn.edu)).


---

# Past GIS Projects
<link rel="stylesheet" href="style.css">
<div class="card-grid">

  <article class="card">
    <img src="images/WMBTSurvivalMap.png" alt="WMBT Barley Survival Average" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Winter Malting Barley Trial Survival Averages</h2>
      <p class="card-description">
        Using RStudio, ArcGIS Pro, Python, and data obtained from the T3 Barley database, data was averaged for Winter Malting Barley Trial (WMBT) survival from 2011 through 2024 and averages were calculated. These averages were then plotted at the field station locations along with the number of site-years recorded for the trial. 
      </p>
      <a href="https://smithlab.cfans.umn.edu/barley/winter-malting-barley-trial" class="card-button">WMBT Trial Info</a>
    </div>
  </article>

  <article class="card">
    <img src="images/WMBTSurvivalIndYearsThru2025.gif" alt="WMBT Survival Ind Years" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Winter Malting Barley Trial Survival - Individual Years</h2>
      <p class="card-description">
        Using RStudio, ArcGIS Pro, Python, and data obtained from T3 Database for the WMBT trial, multiple years of survival data were made into individual maps, and then made into a gif file that cycles through each individual year of survival to examine trends.
      </p>
      <a href="https://smithlab.cfans.umn.edu/barley/winter-malting-barley-trial" class="card-button">WMBT Trial Info</a>
    </div>
  </article>

  <article class="card">
    <img src="images/WMBTYieldDiffMap.png" alt="WMBT Yield Diff Avg" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Winter Barley versus Spring Barley Yield Difference</h2>
      <p class="card-description">
        Using RStudio, ArcGIS Pro, Python, data obtained from T3 Database from WMBT trial, and data obtained from the USDA-NASS API for barley yields across the US. Average differences between winter barley and spring barley yields across years were calculated and then plotted on a map.  
      </p>
      <a href="https://smithlab.cfans.umn.edu/barley/winter-malting-barley-trial" class="card-button">WMBT Trial Info</a>
    </div>
  </article>
  
   <article class="card">
    <img src="images/BarleyYldDiffIndYearsThru2025.gif" alt="WMBT Yield Diff Ind" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Winter Barley versus Spring Barley Yield Difference - Individual Years</h2>
      <p class="card-description">
        Using RStudio, ArcGIS Pro, Python, and data obtained from T3 Database from WMBT trial, and data obtained from the USDA-NASS API for barley yields across the US. Yield differences were calculated (winter barley - spring barley) across individual years and multiple sites in the United States to see yield differences from year to year. These individual maps were then aggregated and cycle through in a .gif file.
      </p>
      <a href="https://smithlab.cfans.umn.edu/barley/winter-malting-barley-trial" class="card-button">WMBT Trial Info</a>
    </div>
  </article>


  <article class="card">
    <img src="images/FlowchartForArialImageryAnalysis.jpg" alt="Aerial Imagery Analysis" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Calculating NDVI values for Spring and Fall and Snow Cover to Examine Trends in Winter Survival</h2>
      <p class="card-description">
        Using Python, ArcGIS Pro, and satellite imagery obtained from Google and PlanetLabs. First examined NDVI values for fall establishment and spring regrowth. Then used compilation of imagery taken during the winter to map snow cover on field over time to visualize snow cover trends.  
      </p>
    </div>
  </article>
  
   <article class="card">
    <img src="images/ToolboxForFindingWeatherStations.jpg" alt="Weather Station Toolbox" class="card-image">
    <div class="card-content">
      <h2 class="card-title">NOAA Weather Station Toolbox</h2>
      <p class="card-description">
        Using Python, and NOAA weather station API a toolbox was created where users can input a target location's latitude and longitude, distance from target point, and years of interest. The toolbox will output a shapefile summarizing available NOAA data and weather stations within the area of interest, how distant it is from the initial target point and a .csv file with information on the weather stations.
      </p>
      <a href="https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily" class="card-button">NOAA GHCNd Info</a>
    </div>
  </article>

</div>
---
# Current Research Projects

<div class="card-grid">

  <article class="card">
    <img src="images/SilphiumFlowerPictureButterfly.jpg" alt="Silphium Picture" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Breeding Perennial Oilseed Silflower for Use in Agricultural Systems</h2>
      <p class="card-description">
        As a technician in the Smith Lab I manage the research plots and breeding program of the potential perennial oilseed Silflower. It is currently being researched as a potential oilseed and/or forage crop. Our goals are to domesticate the plant to incorporate it into agricultural systems to increase sustainability.
      </p>
      <a href="https://smithlab.cfans.umn.edu/silflower-overview" class="card-button">Silflower Smith Lab Website</a>
    </div>
  </article>

  <article class="card">
    <img src="images/AgesYieldReg.jpg" alt="Change In Yield Responses Over Time" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Change In Yield Responses Over Time with Age</h2>
      <p class="card-description">
        We plan to analyze how yield and physiological traits change over time as silflower plants age. We're also seeing how different families respond to aging over time.
      </p>
      <a href="https://youtu.be/JavZId1mO5k?si=lR2r42d92uJl27M1&t=3881" class="card-button">YouTube Video</a>
    </div>
  </article>

  <article class="card">
    <img src="images/SoilSensorPicture1.jpg" alt="Soil Sensor Pic" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Measuring Winter Soil Temperatures in Winter Barley UMN Studies</h2>
      <p class="card-description">
        Using soil sensors at various UMN winter barley trials across Minnesota, we plan to quantify actual field conditions to determine where and under which conditions winter barley survives. Using this data we hope to correlate it to local weather station data and approximate soil conditions to better predict potential winter barley survival across the state.
      </p>
      <a href="https://smithlab.cfans.umn.edu/research/barley-breeding-program#Winter" class="card-button">Smith Lab Winter Barley Page</a>
    </div>
  </article>

  <article class="card">
    <img src="images/BarleyField.JPG" alt="UMN Barley Field" class="card-image">
    <div class="card-content">
      <h2 class="card-title">Using DSSAT Crop Modeling System to Predict Winter Barley Traits</h2>
      <p class="card-description">
        Using existing winter barley data collected by the UMN breeding program, we plan to test the DSSAT crop modeling system to see its effectiveness in predicting winter barley flowering dates, heights and grain yield.
      </p>
    </div>
  </article>
</div>

---

# Software Skills
- R and RStudio statistical software
- ArcGIS Pro
- ArcGIS Online
- Python
- ImageJ
- MySQL for database systems
- Microsoft Suite (Word, Excel, Powerpoint)
- Google Suite (Docs, Sheets, Slides)

---

# Relevant Coursework
- GIS
    - GIS for Natural Resource Management
    - Remote Sensing and Geospatial Analysis of Natural Resources and Environment
    - Intermediate and Advanced Spatial Data Science
    - Spatiotemporal Modelling and Simulation
    - GIS Project Management and Professional Development
- Statistics
    - Data Analysis
    - Experimental Design
    - Nonparametric Methods
    - Applied Biostatistics
    - Applied Regression Analysis
- Computer Science
    - Introduction to Python
    - From GPS, Google Maps, and Uber to Spatial Data Science
    - Andrew Ng's Coursera 3-part course - Machine Learning Fundamentals

---

# Service
- 2026
  - Department of Agronomy and Plant Genetics
    - Inclusion and Belonging Committee Member
    - Departmental Operational Networking Team Member
- 2021 - 2026
  - Silflower Annual Meeting Facilitator
- 2016 - 2018
  - Committee Member for Production Agrculture Symposium at UMN  
- 2017
  - Co-chair for Production Agriculture Symposium at UMN

---

# Website Profiles and Contact Information

<div class="social-logos">
  <a href="www.linkedin.com/in/sydney-schiffner-2846b060" class="logo-img-link" target="_blank" rel="noopener" title="LinkedIn">
    <img src="images/LI-Logo.png" alt="LinkedIn">
  </a>
  <a href="https://scholar.google.com/citations?user=DLiJzXcAAAAJ&hl=en" class="logo-img-link" target="_blank" rel="noopener" title="Google Scholar">
    <img src="images/GoogleScholarLogo2.png" alt="Google Scholar">
  </a>
  <a href="https://cla.umn.edu/about/directory/profile/schif097" class="logo-img-link" target="_blank" rel="noopener" title="MGIS Website Profile">
    <img src="images/MGISProgramLog.png" alt="MGIS Program">
  </a>
  <a href="https://smithlab.cfans.umn.edu/sydney-schiffner" class="logo-img-link" target="_blank" rel="noopener" title="Smith Lab Website Profile">
    <img src="images/SmithLabLogo.png" alt="Smith Lab Profile">
    </a>
</div>

---
# Photos in the field!

[![Pollinator Pics](images/FieldPics/SilflowerPollinatorLink.png)](https://smithlab.cfans.umn.edu/silflower-pollinator-habitat)

