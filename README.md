# ECO346 Assignment 4 (FA24-BED-098)

## Question 1

Map units receiving a value: 126 of 133
Districts with fewer than 50 households: 7
Districts with a share of exactly zero: 43

## Question 2

Five-class quantile breaks (upper bounds): 0.0, 0.77, 3.62, 9.57, 37.68
Districts per quantile class: 43, 8, 25, 25, 25
Own classification (upper bounds): 0 (zero class), 1.98, 5.26, 11.8, 37.68
Fisher-Jenks (upper bounds): 2.75, 8.39, 15.84, 25.89, 37.68
What goes wrong with quantiles: What goes wrong with quantiles

With five quantile classes, 43 of the 126 districts have a share of exactly zero. Identical values cannot be split across classes, so the first class takes all 43 districts instead of about 25, and the next break leaves only 8 districts in the second class. The other three classes hold 25 each, so the classes are very uneven.

Defence of my classification (taqreeban 75 words)

My classification gives exactly zero its own class, which separates "no household receives remittances" from "some households do". Fisher-Jenks puts both in one class (0.0 to 2.7), which hides this difference. The other four classes split the positive shares into quartiles, so each holds a similar number of districts. Fisher-Jenks keeps classes internally similar, but its first class mixes very different situations, while zero is the key message for readers.
Q3: What the province map hides

The province map gives each province a single colour, so it averages away the differences between districts. For example, Khyber Pakhtunkhwa's average is 12.7%, but Hangu reaches 37.7%, and Punjab's average is 5.6% while Gujrat has 29.1%. These high-remittance districts, and the gap between them and the many zero or low-share districts, are only visible on the district map.

Q4: Does a zero share mean no household receives money from abroad?

No. A share of 0.00 only means that none of the 94 sampled households in Umer Kot reported foreign remittances. It does not prove that no household in the district receives them. The 95% interval runs from 0.0 to 4.7%, so some households may well receive money from abroad. For my focus district, the zero means very low or not detected in this sample, not an exact zero.

## Question 5

Three weaknesses of the Fisher-Jenks map:
Q5: Three weaknesses

Classification: the first Fisher-Jenks class (0.0 to 2.7) mixes exact zeros with small positive shares, so the difference between "none" and "some" disappears.
Sample size: districts with fewer than 50 households have unreliable shares because of large sampling variance and weighting effects, and a single dot on the map does not show how large or asymmetric the uncertainty is.
Data gaps and colour: the unsurveyed districts (grey) leave a gap in the data, and similar colour shades make it hard to judge exact shares.

Redesign: figures/fig5_redesign_intervals.svg
Q5: Redesign (150 words se kam)

My redesign (fig5_redesign_intervals.svg) shows each district's estimate with a 95% Wilson interval based on the effective sample size. It immediately shows how long and uncertain the intervals are for districts with few households (orange), and where Umer Kot (red) stands, with an interval from 0.0 to 4.7%. The Fisher-Jenks map hides this uncertainty and the effect of weighting. What the redesign gives up is geography: sorting districts by share removes where each one is, so we cannot see neighbouring clusters such as in Khyber Pakhtunkhwa or northern Punjab, or which areas were not surveyed.
