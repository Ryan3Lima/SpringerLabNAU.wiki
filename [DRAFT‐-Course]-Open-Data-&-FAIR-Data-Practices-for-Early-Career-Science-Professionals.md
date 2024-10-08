# Section 1: Introduction to Open Science and FAIR Data Principles
---
## 1.1 Introduction

### 1.1.1 What is Open Science and Why is it important?

* Open Science aims to make scientific research more accessible, collaborative, and reproducible. It involves sharing data, code, and results openly to benefit the broader research community.

**Benefits include:**
 
> * increased visibility
> * collaboration
> * [reproducibility](https://book.the-turing-way.org/reproducible-research/overview)
> * and potential impact on policy-making and public understanding.

---
### 1.1.2 Overview of FAIR data principles: What do they mean and how do they apply to Research

![Illustration from: _The Turing Way_](https://book.the-turing-way.org/_images/fair-principles.svg)

* **Findable**: How to ensure your data can be discovered
* **Accessible**: Making data available in a way that is easy to access
* **Interoperable**: Using common standards and formats
* **Reusable**: Clear documentation and licensing
---
### 1.1.3 Benefits of Open and FAIR data: Increasing collaboration, reproducibility, and impact.

---
## 1.2 Core Concepts of FAIR Data

### 1.2.1 **Findable**

> The first step in (re)using data is to find it! Descriptive metadata (information about the data such as keywords) is essential.

### 1.2.2 **Accessible**

> Once the user finds the data and software they need to know how to access it. Data could be openly available but it is also possible that authentication and authorization procedures are necessary.

### 1.2.3 **Interoperable**

> Data needs to be integrated with other data and interoperate with applications or workflows.

### 1.2.4 **Reusable**

> Data should be well-described so that they can be used, combined, and extended in different settings.

---
## 1.3 Tools for Open Science

### 1.3.1 [**GitHub**](https://github.com/):
> A web-based platform for version control using Git, enabling collaboration, sharing, and tracking of code changes in research projects.

### 1.3.2 **Markdown**:

> Markdown is a lightweight markup language that you can use to add
formatting elements to plaintext text documents. Created by John Gruber in
2004, Markdown is now one of the world’s most popular markup languages.

### 1.3.3 [**Quarto**](https://quarto.org/):

> Quarto is an open-source scientific and technical publishing system that allows you to create reproducible reports, books, websites, and presentations using R, Python, or Julia.

### 1.3.4 [**RStudio**](https://posit.co/download/rstudio-desktop/):

> An integrated development environment (IDE) for R programming, RStudio supports advanced data analysis, visualization, and report generation.

### 1.3.5 [**JupyterLab**](https://jupyter.org/):

> JupyterLab is an interactive web-based environment for Jupyter notebooks, code, and data. It supports programming in Python and integrates well with Quarto and Markdown for scientific documentation.

### 1.3.6 [**Hydroshare**](https://www.cuahsi.org/data-services/hydroshare):

> An open-source online platform for the sharing and publication of hydrologic data and models.

> HydroShare is a system operated by The Consortium of Universities for the Advancement of Hydrologic Science Inc. (CUAHSI) that enables users to share and publish data and models in a variety of flexible formats, and to make this information available in a citable, shareable and discoverable manner.  HydroShare includes a repository for data and models, and tools (web apps) that can act on content in HydroShare providing users with a gateway to high performance computing and computing in the cloud.

> With HydroShare you can: share data and models with colleagues; manage access to shared content; share, access, visualize, and manipulate a broad set of hydrologic data types and models; publish data and models and obtain a citable digital object identifier (DOI); aggregate resources into collections; discover and access data and models published by others; use the web services application programming interface (API) to programmatically access resources; and use integrated web applications to visualize, analyze and run models with data in HydroShare.

## 1.4 Setting up a GitHub Repository

### 1.4.1 Create a GitHub Account and Repository

#### 1.4.1.1 Visit the GitHub Website

> Open your web browser and go to https://github.com/.

#### 1.4.1.2 Sign Up for a GitHub Account

> Click "Sign up":

> On the GitHub homepage, click the "Sign up" button in the upper-right corner.

> Enter Your Details:

> _Username:_ Choose a unique username. This will be your public handle on GitHub.
> _Email Address:_ Enter a valid email address.
> _Password:_ Choose a strong password.
> Click "Create account" after entering the details.

#### 1.4.1.3 Verify Your Email 

>  GitHub will send a verification email to the address you provided. Go to your email inbox, find the email from GitHub, and click the verification link.

>  Solve the Puzzle:You may be asked to solve a simple puzzle to prove that you're not a robot. Complete the puzzle as instructed.

#### 1.4.1.4 Choose a Plan

**Select a Plan:**

> GitHub offers both free and paid plans. The free plan is usually sufficient for most users.

> Select the plan you prefer and click "Continue.

#### 1.4.1.5 Complete the [introduction-to-github](https://github.com/skills/introduction-to-github) short course 

> * **Who is this for:** New developers, new GitHub users, and students.
> * **What you'll learn:** We'll introduce repositories, branches, commits, and pull requests.
> * **What you'll build:** We'll make a short Markdown file you can use as your [profile README](https://docs.github.com/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme).
> * **Prerequisites:** None. This course is a great introduction for your first day on GitHub.
> * **How long:** This course takes less than one hour to complete.

**In this course, you will:**

> 1. Create a branch
> 2. Commit a file
> 3. Open a pull request
> 4. Merge your pull request

### 1.4.2 Take the Markdown Tutorial

* [Markdown Tutorial](https://www.markdowntutorial.com/)

### 1.4.3 Initialize a new template repository with a README file using Markdown

### 1.4.4 Create a GitHub Repo as a template with an appropriate project structure with folders for data, scripts, and documentation
---
## 1.5 Resources

1. [FAIR Principles Overview](https://www.go-fair.org/fair-principles/)

2. [Open Science Training Handbook](https://open-science-training-handbook.gitbook.io/)

3. [GitHub Documentation] (https://docs.github.com/en)

# Section 2: Organizing and Documenting Your Research Projects

## 2.1 Best Practices for Organizing and Documenting Projects

* Project folder structure: Organizing data, scripts, and results.

* Naming conventions: How to name files, folders, and variables.

* Version control and collaboration using GitHub.

* Writing effective documentation: README files, Data Dictionaries, and Codebooks.

## 2.2 Project Organization

* Using GitHub templates to set up a standardized project structure.

* Practice naming conventions and folder organization.

* Writing a README file with Markdown, including project goals, data descriptions, and methods.

## 2.3 Documenting with Markdown and Quarto

* Introduction to Quarto for creating reports and documentation.

* Writing a basic Markdown document with headers, tables, links, and code snippets.

* Creating a Quarto document from a Jupyter Notebook or RMarkdown file.

## 2.4 Resources

1. [The Turing Way: Research Project Structure](https://the-turing-way.netlify.app/project-design/project-structure.html)

2. A FAIRy Tale [EBook-PDF](https://forskningsdata.dk/fairytale/index.html)

> A FAKE STORY IN A TRUSTWORTHY GUIDE
TO THE FAIR PRINCIPLES FOR RESEARCH DATA.

3. What is FAIR software in 10 Minutes [Youtube](https://www.youtube.com/watch?v=ME8_NRGRhSs&list=PL1CvC6Ez54KDvJbbdLn5rPvf1kInifEh9&index=17)

4. [Markdown Tutorial](https://www.markdowntutorial.com/)

5. [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet/) 

6. [Ultimate Markdown Cheatsheet](https://github.com/lifeparticle/Markdown-Cheatsheet)

7. [Awesome Markdown](https://github.com/mundimark/awesome-markdown)

8. [Quarto Documentation](https://quarto.org/docs/)

9. Documenting Things [Youtube](https://www.youtube.com/watch?v=OVM5Ok7W1NQ);[SlideShow](https://openscapes.github.io/documenting-things/#/title-slide)

10. How to Name Files [Youtube](https://youtu.be/ES1LTlnpLMk) [Github](https://github.com/jennybc/how-to-name-files#how-to-name-files)

11. Data Science Tutorial - Project Structure [youtube](https://www.youtube.com/watch?v=MaIfDPuSlw8) 

Uses Cookiecutter Data Science

12.  **Cookie Cutter Data Science [github](https://github.com/drivendataorg/cookiecutter-data-science)

A logical, reasonably standardized but flexible project structure for doing and sharing data science work.

Cookiecutter Data Science (CCDS) is a tool for setting up a data science project template that incorporates best practices. To learn more about CCDS's philosophy, visit the [project homepage](https://cookiecutter-data-science.drivendata.org/).

13. Project organization by Nikola [html website](http://nikola.me/folder_structure.html)

has downloadable template

# Section 3: Tools for Open Science

## 3.1 Overview of JupyterLab and RStudio for Open Science

### 3.1.1 Introduction to JupyterLab: Interactive computing for Python.

### 3.1.2 Introduction to RStudio: IDE for R programming.

### 3.1.3 Using Quarto to integrate R and Python workflows.

---
## 3.2 Using JupyterLab for Open Science

### 3.2.1 Setting up a Jupyter Notebook environment.

### 3.2.2 Writing and documenting code with Markdown cells.

### 3.2.3 Exporting notebooks as Quarto documents for publication.
---
## 3.3 RStudio and Quarto

### 3.3.1 Setting up an RStudio project.

### 3.3.2 Using RMarkdown or Quarto to document code and results.

### 3.3.3 Integrating RMarkdown or Quarto with GitHub for version control and sharing.
---
## 3.4 Resources

1. [JupyterLab Documentation](https://jupyterlab.readthedocs.io/en/stable/)

2. [RStudio Documentation](https://support.rstudio.com/hc/en-us)

3. [Quarto for Combining Python and R](https://quarto.org/docs/rstudio/)

# Section 4: Typical Open Science Workflow Using HydroShare, RStudio/JupyterLab, Quarto, and GitHub

This workflow leverages a variety of open science tools to create a streamlined and reproducible research project. Each component has a specific role: HydroShare acts as the data repository, RStudio/JupyterLab as the coding environment, Quarto for documentation, GitHub for version control, and the integration of these tools to share a polished, reproducible workflow with others.

---

## 4.1 Data Storage and Sharing with HydroShare**

### 4.1.1. **Create a HydroShare Account**
   - Go to [HydroShare](https://www.hydroshare.org/) and create an account or log in.
   - Create a new resource in HydroShare and upload your research data (e.g., raw data, processed data, supplementary materials).
   
### 4.1.2. **Generate a Data Repository DOI**
   - Once the data is uploaded, HydroShare will generate a unique Digital Object Identifier (DOI) for the resource. This DOI can be referenced in your documentation, publications, and project files to ensure others can access your dataset.

### 4.1.3. **Set Metadata and Licensing**
   - Provide appropriate metadata for your data, such as title, authors, abstract, and keywords. Choose a license (e.g., CC-BY) to specify usage rights.

### 4.1.4. **Share the Resource**
   - Set the resource visibility to public if you want others to access and use it. HydroShare provides tools for collaboration, so you can invite team members to contribute.

---

## 4.2 Coding in RStudio or JupyterLab**

### 4.2.1. **Set Up Your Coding Environment**
   - Choose your coding environment: RStudio for R projects or JupyterLab for Python projects. If you’re using both languages, you can integrate them using Quarto.
   - Create a new project in RStudio or JupyterLab, and set up your directory structure to match your project needs:
     - `data/` for raw and processed data.
     - `scripts/` for your analysis scripts.
     - `outputs/` for results, tables, and figures.

### 4.2.2. **Access and Reference Data from HydroShare**
   - Use the HydroShare Python or R API to access the data directly from your HydroShare repository in your coding environment. This allows you to pull the data directly without needing to download it manually.
   - **Example**: Using the `hsclient` library in Python or `hydroshare` R package to authenticate and access data.
   - Import the data into your coding environment using the DOI generated in HydroShare.

### 4.2.3. **Develop and Document Code**
   - Write your data analysis scripts, keeping your code modular and well-documented using comments and Markdown cells (in Jupyter) or RMarkdown chunks (in RStudio).
   - Save scripts and intermediate data outputs back to your project directory.

---

## 4.3 Documenting with Quarto**

### 4.3.1. **Create a Quarto Document**
   - Initialize a Quarto document in your project. Use `.qmd` (Quarto Markdown) files to document your workflow, integrating code chunks from either R, Python, or both.
   - Start by creating a new document:  
     ```bash
     quarto create-project my_project --type website
     ```

### 4.3.2. **Include Metadata and Analysis Details**
   - Use YAML headers at the top of your Quarto document to specify the title, author, date, and other metadata.
   - Embed your code in the Quarto document using the following format:
     ```markdown
     ```{r}
     # R code example
     summary(my_data)
     ```
     ```
     or for Python:
     ```markdown
     ```{python}
     # Python code example
     import pandas as pd
     pd.read_csv('data.csv').head()
     ```
     ```
   - Reference your HydroShare DOI in the document to ensure data provenance.

### 4.3.3. **Generate Reproducible Reports and Visualizations**
   - Run Quarto to render your document into HTML, PDF, or Word format. The rendered document will include formatted text, tables, figures, and inline code outputs.
   - Example command:
     ```bash
     quarto render my_report.qmd
     ```

---

## 4.4 Version Control and Collaboration with GitHub**

### 4.4.1. **Create a GitHub Repository**
   - Create a new repository on [GitHub](https://github.com/) and initialize it with a README file.
   - Clone the repository locally to your machine:
     ```bash
     git clone https://github.com/username/repo-name.git
     ```

### 4.4.2. **Add Project Files to GitHub**
   - Add your project files, including the Quarto documents (`.qmd`), scripts, and any configuration files, to the repository. Commit and push your changes regularly:
     ```bash
     git add .
     git commit -m "Initial commit"
     git push origin main
     ```

### 4.4.3. **Set Up GitHub Pages for Documentation**
   - Enable GitHub Pages for your repository to serve your Quarto-generated website or documentation.
   - Go to the repository settings and select the source branch for GitHub Pages (e.g., `main` or `gh-pages` branch).
   - Use the command:
     ```bash
     quarto publish gh-pages
     ```
   - This will push your Quarto HTML files to the `gh-pages` branch and serve them as a website, making it easy to share the documentation with others.

### 4.4.4. **Collaborate with Other Users**
   - Use GitHub issues and pull requests to track changes, discuss modifications, and incorporate feedback from collaborators.

---

## 4.5 Sharing and Publishing Your Workflow and Documentation**

### 4.5.1. **Integrate HydroShare DOI in Documentation**
   - Include the HydroShare DOI in your Quarto documentation to provide easy access to the data and ensure provenance and reproducibility.
   
### 4.5.2. **Publish the Quarto Report as a Website or PDF**
   - Use Quarto to generate a static website, PDF, or other formats from your project files. The documentation will contain all code, outputs, and references needed to replicate your analysis.

### 4.5.3. **Share the GitHub Repository**
   - Share the link to your GitHub repository with others. The repository should include your Quarto documents, scripts, and any necessary instructions for reproducing the analysis.

### 4.5.4. **Cite Your Work**
   - Use the HydroShare DOI and GitHub repository link in any publications, reports, or presentations to ensure proper citation and acknowledgment of your workflow and data.

---

By following this workflow, you ensure that your research is transparent, reproducible, and accessible to others, embodying the principles of Open Science and FAIR data practices.

---
# Section 5: Other Resources

## 5.1 Open Science Tools & Resources

1. [Open Science Framework (OSF)](https://osf.io/)

> Introduction to OSF [youtube](https://www.youtube.com/watch?v=X07mBq2tnMg)

**Preregistration**
> Allows you to register a project with a DOI (can make private or embargo for up to 4 years)
> creates a frozen snapshot of a project concept

**Project Space**
> Provides avenue for storing data within a project space **Project Space**, is a flexible, editable, sandbox like environment where you can share data and workspace with others at different institutions.
> Project spaces are compatible with: DataCite, Mendeley, Zotero, Box, DropBox, GoogleDrive, R, GitHub, AWS, ORCiD, google Scholar, Crossref
> includes WIKI

2. [Data Carpentry Workshops] (https://datacarpentry.org/)

3. [Software Carpentry Workshops] (https://software-carpentry.org/)

4. [Open Science MOOC](https://opensciencemooc.eu/)

## 5.2 Community and Support

1. **OpenScapes** - Open Data Initiative [Quarto-Website](https://openscapes.org/)

> OpenScapes is a community-driven initiative focused on promoting open data science practices, collaboration, and reproducibility within the environmental and Earth science research communities. It provides mentorship, training, and resources to researchers, encouraging the use of open-source tools and workflows to make science more transparent and accessible. OpenScapes aims to create a culture of open science by building communities of practice and offering guidance on using platforms such as R, Python, GitHub, and cloud computing services.

2. [The Carpentries Community](https://carpentries.org/)

## 5.3 Books and Reading

1. **_The Turing Way_** - [Quarto-EBook](https://book.the-turing-way.org/index.html)

> The Turing Way is an open science, open collaboration, and community-driven project. We involve and support a diverse community of contributors to make data science accessible, comprehensible and effective for everyone. Our goal is to provide all the information that researchers, data scientists, software engineers, policymakers, and other practitioners in academia, industry, government and the public sector need to ensure that the projects they work on are easy to reproduce and reuse.

2. **_Open Science Training Handbook_** [Ebook](https://open-science-training-handbook.gitbook.io/book/01introduction)

> an open, living handbook on Open Science training.

## 5.4 Templates

1. **Cookie Cutter Data Science [github](https://github.com/drivendataorg/cookiecutter-data-science)

A logical, reasonably standardized but flexible project structure for doing and sharing data science work.

Cookiecutter Data Science (CCDS) is a tool for setting up a data science project template that incorporates best practices. To learn more about CCDS's philosophy, visit the [project homepage](https://cookiecutter-data-science.drivendata.org/).
  
# 6. Glossary

**Reproducible**

> 1) Authors provide all the necessary data and the computer codes to run the analysis again, re-creating the results. ([Claerbout & Karrenback](https://book.the-turing-way.org/afterword/bibliography#id46))

> 2) (Different team, different experimental setup.) The measurement can be obtained with stated precision by a different team, a different measuring system, in a different location on multiple trials. For computational experiments, this means that an independent group can obtain the same result using artifacts which they develop completely independently. ([Association of Computing Machinery](https://book.the-turing-way.org/afterword/bibliography#id47))

**Computational reproducibility**

> When detailed information is provided about code, software, hardware and implementation details.([_The Turing Way_](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions))

**Empirical reproducibility**

> When detailed information is provided about non-computational empirical scientific experiments and observations. In practice, this is enabled by making the data and details of how it was collected freely available. ([_The Turing Way_](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions))

**Statistical reproducibility**

> When detailed information is provided, for example, about the choice of statistical tests, model parameters, and threshold values. This mostly relates to pre-registration of study design to prevent p-value hacking and other manipulations.([_The Turing Way_](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions))

  
**Replicable**

> 1) A study that arrives at the same scientific findings as another study, collecting new data (possibly with different methods) and completing new analyses ([Claerbout & Karrenback](https://book.the-turing-way.org/afterword/bibliography#id46))

> 2) ((Different team, same experimental setup.) The measurement can be obtained with stated precision by a different team using the same measurement procedure, the same measuring system, under the same operating conditions, in the same or a different location on multiple trials. For computational experiments, this means that an independent group can obtain the same result using the author’s artifacts. ([Association of Computing Machinery](https://book.the-turing-way.org/afterword/bibliography#id47))

**Robust**

> A result is robust when the same dataset is subjected to different analysis workflows to answer the same research question (for example one pipeline written in R and another written in Python) and a qualitatively similar or identical answer is produced. Robust results show that the work is not dependent on the specificities of the programming language chosen to perform the analysis.([_The Turing Way_](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions))

**Generalizable**

> Combining replicable and robust findings allow us to form generalizable results. Note that running an analysis on a different software implementation and with a different dataset does not provide generalized results. There will be many more steps to know how well the work applies to all the different aspects of the research question. Generalization is an important step towards understanding that the result is not dependent on a particular dataset nor a particular version of the analysis pipeline. ([_The Turing Way_](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions))



