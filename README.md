# Merge Time Ranges – NodeJS Module

This project contains my solution for the **SDE Assignment - Nov 2025** by SaralWeb.

## Function
The module exports a single function:

`mergeTimeRanges(ranges, threshold)`

It merges time ranges that:
- overlap  
- touch  
- or have a gap less than or equal to the given threshold  

The output is sorted and non-overlapping.

## Usage Example
```js
const { mergeTimeRanges } = require('./my-module');

console.log(
  mergeTimeRanges(
    [
      [1000, 2000],
      [2500, 4000],
      [3900, 4100]
    ],
    200
  )
);
