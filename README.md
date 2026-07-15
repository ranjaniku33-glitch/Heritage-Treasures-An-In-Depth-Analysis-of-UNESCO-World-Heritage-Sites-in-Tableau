# 📊 Data Visualization & Dashboard Project

A complete end-to-end data analytics project covering data extraction from a database, data preparation, visualization, dashboard & story creation, performance testing, and web integration using **Flask**.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Project Milestones](#project-milestones)
  - [1. Data Collection & Extraction from Database](#1-data-collection--extraction-from-database)
  - [2. Data Preparation](#2-data-preparation)
  - [3. Data Visualization](#3-data-visualization)
  - [4. Dashboard](#4-dashboard)
  - [5. Story](#5-story)
  - [6. Performance Testing](#6-performance-testing)
  - [7. Web Integration](#7-web-integration)
  - [8. Project Demonstration & Documentation](#8-project-demonstration--documentation)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [How to Run](#how-to-run)
- [Team](#team)
- [License](#license)

---

## 📖 Project Overview

This project focuses on building a complete data analytics pipeline — starting from raw data extraction out of a database, moving through data cleaning and preparation, building meaningful visualizations, assembling them into an interactive dashboard and a data-driven story, testing the performance of the visual analytics solution, and finally embedding the entire dashboard/story into a web application built with **Flask**.

The goal is to deliver a fully functional, responsive, and well-documented analytics solution that can be demonstrated end-to-end.

---

## 🚀 Project Milestones

### 1. Data Collection & Extraction from Database
**Progress: 0%**

- [ ] Downloading the dataset
- [ ] Loading the dataset into the working environment

**Tasks:**
- Connect to the source database (SQL/NoSQL/CSV export, etc.)
- Extract the required tables/records relevant to the analysis
- Download and store the raw dataset locally/on cloud storage
- Load the dataset into the analytics tool/environment (Pandas, Tableau, Power BI, etc.)
- Validate that the data loaded correctly (row counts, schema checks)

---

### 2. Data Preparation
**Progress: 0%**

- [ ] Prepare the data for visualization

**Tasks:**
- Handle missing values, duplicates, and inconsistent data types
- Perform necessary joins/merges across tables
- Create calculated fields/derived columns required for analysis
- Normalize/standardize column names and formats
- Export/save the cleaned dataset for the visualization stage

---

### 3. Data Visualization
**Progress: 0%**

- [ ] Number of Unique Visualizations

**Tasks:**
- Identify key metrics and KPIs to visualize
- Build multiple unique chart types (bar, line, pie, heatmap, scatter, map, etc.)
- Apply appropriate filters, parameters, and drill-downs
- Ensure each visualization answers a specific business question
- Maintain consistent color themes and formatting across charts

---

### 4. Dashboard
**Progress: 0%**

- [ ] Responsive design of the dashboard

**Tasks:**
- Arrange visualizations into a cohesive, single-page dashboard
- Ensure the dashboard is responsive across screen sizes/devices
- Add interactive filters, actions, and tooltips
- Apply consistent branding, layout, and navigation
- Test usability and readability of the dashboard

---

### 5. Story
**Progress: 0%**

- [ ] Number of scenes in the story

**Tasks:**
- Plan a narrative flow using the dashboard and visualizations
- Build multiple scenes that walk the viewer through insights step-by-step
- Add captions/annotations to guide the audience through each scene
- Ensure logical progression from problem → analysis → insight → conclusion

---

### 6. Performance Testing
**Progress: 0%**

- [ ] Amount of data loaded
- [ ] Utilization of data filters
- [ ] Number of visualizations/graphs

**Tasks:**
- Test dashboard/story performance with varying data volumes
- Measure load times with filters applied/removed
- Check rendering performance with multiple visualizations active
- Optimize queries/extracts for faster performance
- Document performance benchmarks and improvements made

---

### 7. Web Integration
**Progress: 0%**

- [ ] Publishing
- [ ] Dashboard and Story embed with UI using Flask

**Tasks:**
- Publish the dashboard/story to the appropriate server (Tableau Server/Public, Power BI Service, etc.)
- Build a Flask web application to host the embedded dashboard/story
- Design the UI/UX for the web page hosting the embed
- Test embedded visuals for responsiveness within the Flask app
- Deploy the Flask application (locally or on a cloud platform)

---

### 8. Project Demonstration & Documentation
**Progress: 0%**

- [ ] Record explanation video for the end-to-end project solution
- [ ] Project documentation — step-by-step development procedure

**Tasks:**
- Record a walkthrough video explaining the complete solution
- Document each phase of development with screenshots/steps
- Include setup instructions, challenges faced, and solutions
- Compile a final report/presentation summarizing the project

---

## 🛠 Tech Stack

| Layer                  | Technology                          |
|------------------------|--------------------------------------|
| Database                | SQL / MySQL / PostgreSQL / MongoDB   |
| Data Preparation        | Python (Pandas), Excel               |
| Data Visualization      | Tableau / Power BI                   |
| Dashboard & Story       | Tableau / Power BI                   |
| Web Integration          | Flask (Python)                       |
| Documentation            | Markdown, Video Recording Tools      |

---

## 📁 Project Structure

```
project-root/
│
├── data/
│   ├── raw/                # Raw extracted data from database
│   └── processed/          # Cleaned & prepared data
│
├── notebooks/
│   └── data_preparation.ipynb
│
├── visualizations/
│   └── (exported charts, dashboard files, story files)
│
├── flask_app/
│   ├── app.py               # Flask application entry point
│   ├── templates/
│   │   └── index.html       # UI hosting the embedded dashboard/story
│   ├── static/
│   │   ├── css/
│   │   └── js/
│   └── requirements.txt
│
├── docs/
│   ├── documentation.md      # Step-by-step development documentation
│   └── demo_video_link.md    # Link to the recorded explanation video
│
└── README.md
```

---

## ⚙️ Setup & Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project-root
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r flask_app/requirements.txt
   ```

4. **Set up the database connection**
   - Update database credentials in the config file
   - Ensure the database is running and accessible

---

## ▶️ How to Run

1. **Extract & prepare the data**
   ```bash
   python data_preparation.py
   ```

2. **Open the dashboard/story tool** (Tableau/Power BI) and load the prepared dataset

3. **Publish the dashboard/story** to the server and copy the embed URL

4. **Run the Flask application**
   ```bash
   cd flask_app
   python app.py
   ```

5. **View the project**
   - Open your browser and navigate to `http://127.0.0.1:5000`

---

## 👥 Team

| Avatar | Name                  | Email                            | Role        |
|--------|------------------------|-----------------------------------|-------------|
| RK     | Ranjani Kumari         | ranjaniku33@gmail.com            | Team Lead   |
| BT     | Bhavya Tupakula        | bhavyatupakula13@gmail.com       | Member      |
| MD     | M Dushyanth            | dushyanthmudam@gmail.com         | Member      |
| NN     | Neerugatti Nagesh      | neerugattinagesh@gmail.com       | Member      |
| VK     | Vijay Kumar            | vk7645078@gmail.com              | Member      |

---

## 📄 License

This project is developed for academic/demonstration purposes. All rights reserved by the project team listed above.

---

## 📌 Overall Progress Tracker

| Milestone                              | Progress |
|-----------------------------------------|----------|
| Data Collection & Extraction from Database | 0% |
| Data Preparation                        | 0% |
| Data Visualization                      | 0% |
| Dashboard                               | 0% |
| Story                                   | 0% |
| Performance Testing                     | 0% |
| Web Integration                         | 0% |
| Project Demonstration & Documentation   | 0% |

> Update the progress percentages as each milestone is completed.
