# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.

    *** I considered this Marimekko Chart of US economy a BAD chart. ***
    *** https://public.flourish.studio/visualisation/25763897/?full ***

Why?
    The chart has a high cognitive load, which I learned is a common disadvantage of Mekko (mosaic) charts. 
    - Comprehension of the are of each box is difficult in a 2D image. Because both the height and width change at once, it is hard to tell exactly how much "better" one market is than another without doing mental math. Of course this visualization is equipped with the option of pointing on each box to receive more information on it instantly. However, this interaction witht the visualization may not be practical in all settings, like a physical poster presentation. 

    -- While the vertical bars start at the same zero line, the horizontal "Profit Margin" widths do not. Because the bars are stacked, you cannot easily compare the width of the Canada bar (at the top) to the Brazil bar (at the bottom). This "shifting baseline" makes it difficult to accurately judge which markets have the best margins at a glance.

    --- The sorting of this visualization is confusing. The bars are not sorted in a way that guides the viewer. The U.S. is the largest market but sits in the middle, and Canada has the highest margin but sits at the top. Also, the chart compares specific countries (U.S., Canada) with entire continents (Europe) and randomly picks developed and emerging countries without any context (e.g. is this a G7, G20 comparison?). This lack of a clear hierarchy and it makes the data harder to process quickly.

Ways to improve?

    - Switch to a Grouped Bar Chart. With one bar representing the Revenue Share & other one Profit Margin. This way they would have the same baseline and it is easier to follow and compare other countries to the US. 
    --  Additionally, maybe more clarification for the set of countries being compared can be added to the title. 
    --- Some changes to the Mekko chart can also be helpful, like sorting the bars by Revenue Share (from tallest to shortest) or by Profit Margin (from widest to narrowest). This creates a visual hierarchy.

*** I considered this Marimekko Chart of US economy a GOOD chart. *** 
*** https://public.flourish.studio/visualisation/20431769/?full *** 

- Why Good?

      - Anyone familiar with the US map can instantly grasp an idea of population growth and that growth is higher in West vs the East. 

      -- Effective Diverging Color Palette: The use of teal for growth and pink for decline is an excellent choice. Since the data has a midpoint of 0, a diverging scale allows the viewer to instantly distinguish between two opposite trends. The colors are distinct and the intensity of the color clearly matches the intensity of the data.
      ---  Data is as detailed as county level and not just by state. This level of detail provides a more honest and accurate picture of the data than a simpler map with only the states would.It also provides visual details of the area of each county and seems like West with higher growth has bigger counties too (this of course could be a caveat too which I have outlined below).

- How to improve?

       - In maps like this, large, empty rural counties take up a lot of visual space, while tiny, packed urban counties (like New York City) are almost invisible. A better version might include "zoomed-in" callouts for major metropolitan areas (Of course the digital version allows users to zoom in and out or even search for specific county using the search option).

       -- While the color scale is good, the legend labels (-10 to 10) lack units (is it per 1,000 people? a percentage?). Adding a clearer unit of measurement and making the font slightly larger would make the chart more accessible to a general audience without them having to guess the scale.


      






      ```
    - How could this data visualization have been improved?  
      ```
      Your answer...






      
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 01/26/2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
