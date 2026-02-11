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

The primary audience is recreational anglers in Ontario, fishing license holders, and individuals interested in understanding fishing opportunities across different management zones. A secondary audience includes fisheries managers, conservation groups, and policy analysts who monitor access to year-round fishing.

    > What information or message are you trying to convey with your visualization? 

The visualization shows how the number of fish species that can be fished year-round varies significantly across Ontario’s 20 fishing management zones. It highlights that many zones (especially in the north and central regions) offer 10–12 species with open-all-year seasons, while some zones (particularly in southern Ontario) have notably fewer year-round options (as low as 4–6 species). The message is that year-round fishing opportunities are not uniform across the province, with some zones providing much greater flexibility for anglers.   

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

I chose a fish-themed color for the bars (aquatic shade) to visually connect the chart to the topic of fishing.
It also makes the visualization more lively and less monotonous.
Added direct data labels (the exact number of species) on top of each bar using plt.text().
Positioned the labels slightly above the bar top (height + 0.1) with centered horizontal alignment (ha='center') and bold text (fontweight='bold') so viewers can instantly see the precise count without needing to estimate from the y-axis or grid. Included light horizontal grid lines (plt.grid(axis='y', linestyle='--', alpha=0.7, zorder=0)) to help viewers compare bar heights across zones more easily.
Kept the grid subtle (dashed, low opacity, drawn behind bars with zorder=0) so it supports rather than competes with the data.
Added descriptive zone names (like "1 - Far North / Hudson Bay", "6 - Northwest / Northeastern") using a dictionary lookup and plt.xticks(labels=...).
This makes the chart self-explanatory — viewers immediately understand which geographic region each zone corresponds to without needing an external legend or reference.
Rotated labels 45° (rotation=45, ha='right') to prevent overlap and improve readability of longer zone descriptions.
Minimalism & focus on data
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

The code is fully scripted in Python, using standard libraries (Pandas and Matplotlib), and references the exact CSV filename. Anyone with Python installed can run the code with the dataset to reproduce the exact plot. This makes it highly reproducible.

    > How did you ensure that your data visualization is accessible?  

Used clear labels, and a simple design avoiding complex patterns. The code can be modified to add alt text if saved as an image, and the bar chart format is compatible with screen readers when exported to accessible formats like PDF. Also, added fish amount (the numbers on top of each bar) in addition to the grid, so it is easily understandable.

    > Who are the individuals and communities who might be impacted by your visualization? 
    
Recreational anglers, Indigenous communities and traditional fishers — may use this to understand regulatory access in traditional territories. Fisheries management staff and policymakers — highlights differences in regulatory design across zones. Tourism operators and outfitters — may use it to promote zones with greater year-round fishing appeal.
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

Included:
Zone Number (x-axis) and zone titles
Count of unique species with “Open all year” season (y-axis)

Excluded:
French translations (not needed for the English-language audience/visual).
Specific species names (too detailed for the high-level comparison).
Catch/possession limits and size restrictions (not the focus of this visualization).
Seasons other than “Open all year” (just year-round opportunity).
Effective/expiry dates (all 2026, so constant).

    > What ‘underwater labour’ contributed to your final data visualization product?

Reading and understanding the multi-sheet Excel structure.
Testing different ways to filter for “Open all year”
Grouping by zone and counting unique species (avoiding double-counting).
Debugging pandas read_excel errors (installing openpyxl).
Iterating on matplotlib styling: choosing colors, label positions, grid opacity, font sizes, rotation angle.
Trial-and-error to get the text labels centered and slightly offset without overlapping.
Checking that all zones present in the data were displayed correctly on the x-axis.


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
