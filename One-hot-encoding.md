If among the features there are features with a finite set of values (for example, "healthy", "sick", "dead"), converts it into a set of features, each of which is equal to 1 only for the desired value

For example: `[healthy, sick, dead, healthy] -> [[1, 0, 0], [0, 1, 0], [0, 0, 1], [1, 0, 0]]`