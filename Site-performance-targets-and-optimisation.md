**CMS Site Performance - Targets and Optimisations** 



Our target for performance of the site is for the majority of pages to have lighthouse performance scores of 85 or above. For pages containing choropleth maps (which are data heavy because of the GeoJson boundary shapes) lighthouse performance scores of 70 or above.  We also aim for pages to meet the 'Good' classification as specified in the [Google PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about) and shown in the table below.

|                 | Good |         Needs Improvement     |          Poor   |
| :------------------ | :---------------- | :--------------- | ----------- |
| FCP                 | [0, 1800ms]       | (1800ms, 3000ms] | over 3000ms |
| FID                 | [0, 100ms]        | (100ms, 300ms]   | over 300ms  |
| LCP                 | [0, 2500ms]       | (2500ms, 4000ms] | over 4000ms |
| CLS                 | [0, 0.1]          | (0.1, 0.25]      | over 0.25   |
| INP (experimental)  | [0, 200ms]        | (200ms, 500ms]   | over 500ms  |
| TTFB (experimental) | [0, 800ms]        | (800ms, 1800ms]  | over 1800ms |



In October 2022 we carried out a [spike](https://app.zenhub.com/workspaces/cogs-dd-cms-61e83b63053eb70011d37b4f/issues/gh/gss-cogs/dd-cms/638) to measure the current performance of the site and establish potential routes to improving the performance.

**We established the following baseline performance for some key pages of the Climate Change site:**

| Page                                 | Lighthouse performance score |
| ------------------------------------ | ---------------------------- |
| Landing page                         | 82                           |
| Cookies page                         | 91                           |
| Climate and weather dashboard        | 60                           |
| The UK's climate is changing article | 37                           |
| Articles landing page                | 68                           |



**We identified a list of possible actions to improve performance:**

1. Further explore the causes of long server response times by:

   - [employing logging](../../issues/684)

   - experimenting with [caching in NGINX](../../issues/687) or Volto

   - experimenting with [higher resources for the pods](../../issues/690) in the cluster (potentially a RAM issue?)

   - check whether unnecessary SPAQRL queries are being executed on each content request.

2. Keep in mind the possibility of creating an option for inline figure blocks that would result in a single request for all charts on a given page.

3. Highlight best practice to content creators of not adding too many charts and maps to a single page.

4. Further explore possibilities for Server Side Rendering.

5. Implement a [site wide properties feature](../../issues/667) which should ensure smoother loading of some key UI elements like the site title and phase banner. 

6. Split [JS bundles](../../issues/745) where possible into smaller chunks that load JavaScript only when required. A notable library to target is Plotly.JS which is  particularly large at 1MB even when gzipped.

   

**Applied optimisations and their effects**



| Optimisation                                                 | Effect on Lighthouse performance score                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Additional computing resources for the cluster               | No change in scores                                          |
| Check if additional/unexpected requests were being executed against PMD for charts | Additional requests are not being made. The chart data are stored in the Volto blocks. |
| Caching with NGINX                                           | TBC                                                          |
| Caching in Plone                                             | We enabled caching in the Plone control panel and this gave no noticable change in scores. |
| Split the Plotly.Js bundle into basic and geo bundles        | TBC - Implemented in issue [#138](https://app.zenhub.com/workspaces/cogs-dd-cms-61e83b63053eb70011d37b4f/issues/gh/gss-cogs/chart-builder/138) |
| Implement site-wide properties and optimisations to how they are loaded. | TBC                                                             |
|                                                              |                                                              |



**Lighthouse performance scores after applying optimisations for some key pages of the site:**

| Page                                 | Lighthouse performance score |
| ------------------------------------ | ---------------------------- |
| Landing page                         | 85                           |
| Cookies page                         | 91                           |
| Climate and weather dashboard        | 66                           |
| The UK's climate is changing article | 65                           |
| Articles landing page                | 68                           |



**Summary**

In summary, the optimisations have led to greater improvements on the worst performing pages. For example the article the UK's climate is changing has increased from an originally poor score of 37 up to an acceptable 65. 

There is still improvement needed however, as article pages are not yet performing above the 70 threshold expected.
