# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  

Visualization with Flourish: This link contains all information in a presentation format.
https://www.canva.com/design/DAHA4MNXuM8/nrk9-MVsbaXyFQ61q-Jc3Q/edit?utm_content=DAHA4MNXuM8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton 

*** Markdown for visualization using python: ***

- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?

Python with the Matplotlib library for plotting and Pandas for data manipulation.

    > Who is your intended audience? 

Safety regulators, training providers, and workplace health and safety professionals in Ontario who are interested in trends in approved Working at Heights programs.

    > What information or message are you trying to convey with your visualization? 

The visualization shows the distribution of approval dates for Working at Heights training providers over time, highlighting trends such as peaks in approvals (e.g., around 2015-2017 when regulations may have been 
introduced or enforced or were less strict or the market for training was not saturated), to convey how the number of new approved providers has evolved (decreased in this case).    

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

I considered simplicity, clarity, and readability. I used a bar chart for categorical time-based data; applied a skyblue color for bars to make it visually appealing without overwhelming. Rotated x-axis labels for better readability; added a grid on the y-axis for easier value estimation and used a descriptive title, labels, and tight layout to avoid clutter. These ensure the plot is easy to interpret at a glance.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

The code is fully scripted in Python, using standard libraries (Pandas and Matplotlib), and references the exact CSV filename. Anyone with Python installed can run the code with the dataset to reproduce the exact plot. This makes it highly reproducible.

    > How did you ensure that your data visualization is accessible?  

Used high-contrast colors (dark text on light background), clear labels, and a simple design avoiding complex patterns. The code can be modified to add alt text if saved as an image, and the bar chart format is compatible with screen readers when exported to accessible formats like PDF.

    > Who are the individuals and communities who might be impacted by your visualization? 
    
Workplace safety trainers, regulators in Ontario's Ministry of Labour, immigrant workers seeking training (given language variations), and construction industry workers who rely on these programs for compliance and safety.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

Included 'Approval date' (extracted to year) for the x-axis and count of providers for the y-axis, as it directly shows temporal trends. Excluded features like provider names, addresses, and phones as they are too granular and not relevant to the trend; websites and languages were excluded to focus on approval volume over time rather than diversity.

    > What ‘underwater labour’ contributed to your final data visualization product?

Data cleaning (handling date formats with pd.to_datetime and errors='coerce' for any invalid dates), library imports, figuring out value counts and sorting, testing plot aesthetics (figsize, rotation, grid), and ensuring the code runs without errors on the specific CSV structure.

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 02/02/2026`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * This file (assignment_3.md)
        * Two data visualizations 
        * Two markdown files for each both visualizations with their written descriptions.
        * Link to your dataset of choice.
        * Complete and commented code as an appendix (for your visualization made with Python, and for the other, if relevant) 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
