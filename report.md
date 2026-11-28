### Question 1

a) The number of rows was found by running standard `len()` on the generated pandas dataframe and the number of columns by the `dtypes` attribute.
Here's the table using the `describe()` method
![[Pasted image 20261114114755.png]]
The `describe()` method provides descriptive statistics, which by default only uses the numeric columns, hence `Datum` and `Strasse` are ignored in this table as these have the type `str`.

b)![[fig-Deployments vs Day-3.svg]]
*We used the default option of displaying values from the most to the least.*
As one can see, there are a lot more trap deployments(atleast 2.85 times) in the work week as compared to the weekend.

c) 
i) The width of a single bin is 12. This comes from the fact that the min value is 0 and the max value is 360(*from output of `describe()` in question a*), so for the desired equal 30 bins, each bin will be of length 12. 
The interval range for first two bins are \[0, 12) and \[12,24).
ii)![[fig-Violations and deployments.svg]]
iii) Since these are continuous values, without binning the bar chart will end up having each individual violation count as an x axis value. This is not particularly useful since in the visualizations gaps in the count data will not be displayed.
iv) The shape of the histogram suggests that most of the deployments catch only a few violators. The long tail could point to special cases like rush hour or a downward slope where there were a lot of violations but we can say that generally the drivers are rule abiding. 

d) 
i) ![[Pasted image 20261114154310.png]]
ii) ![[fig-Violations by Traffic Category.svg]]
iii) The absolute values of the median and the IQR increase with increasing vehicle count. Increase in median refers to more violations committed and increasing IQR refers to an increase in spread of the  middle 50% of the observed data. The absolute numbers shouldnt be directly compared since by definition the increasing trend is bound to appear naturally. Normalising the violation count by the mean of their respective traffic category provides better assessment across the categories. 

### Question 2

a) 
i) For the centroid it was simply finding the mean coordinates after grouping. However for the middle nodes, it was a quite involved process. Heres the process we followed
- finding the max start distances in each strasse and achseid sub group
- then comparing on the strasse level to find `major_achseids` with idxmax()
- we compute `midpoints` next with filtering the max start distances for the `major_achseids`
- next we look up the actual nodes in these `major_achseids`
- we add a column `dist_to_midpt` to compute absolute distance between the nodes start distance and the midpoint
- finally filtering the nodes with `loc()` and `idxmin()` to get closest middle nodes
The nodes were verified to match the provided file exactly

ii) Comparing middle and centroid nodes gives
Median = 105.01
Maximum distance = 1129.86
Name of the street with largest distance is Monschauer Straße
![[fig-Nodes of Monschauer Straße.svg]]

iii) The centroid can be a bad representative as it can lie outside of the street its meant to represent. If the street is especially curved then the centroid can land way further than the other nodes of the street. It's also especially sensitive to outliers or data quality issues.

b)
i) ![[fig-K vs Error.svg]]
![[fig-K vs Silhoutte score.svg]]

ii) From analysing the first plot, the trend is clear: More clusters refer to better fitting of each sample reducing the L2 error. However choosing the value of k resulting in the least value is by definition overfitting so we need to find a value for k which softly balances this dynamic between error value and meaningful separation.
The second plot of the silhouette score helps in this regard. Its range is \[-1,1\] and it refers to if an individual sample is placed in the right cluster. In the plot k=13 shows the best score after k=2. Heres how the clusters look. Qualitatively and quantitatively k=13 shows a good fit.![[fig-KMeans clustering (K=13).svg]]

c)  
i) 
![[fig-KMeans clustering with k=8.svg]]
ii) ![[Pasted image 20261124114116.png]]

iii) In case of fewer clusters, since more streets are grouped in there, our predictions will get less spatially specific. We do have more trap deployments for better predictions cluster wise but we cannot be very precise. Alternatively if we have a lot of clusters, we can expect better local specificity but since the number of observations will be lesser per cluster, our prediction quality might be affected. So k = 8 represents a trade off between spatial detail and having sufficient trap deployments to make meaningful predictions

d) We think the following are the limitations of this approach:
i) It is entirely possible that two streets that are geographically close might actually be farther when travelling by a vehicle. For ex: there could be a barrier that prevents one from reaching the other street. Our representative point being the middle node also discards the shape of the street which might be a important factor.
ii) The streets that are measured change every year. This points to a  concept drift problem, that is a time-based change in trap deployment is not considered.