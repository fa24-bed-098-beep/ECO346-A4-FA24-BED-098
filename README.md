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
