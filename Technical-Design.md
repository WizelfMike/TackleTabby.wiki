# Match and Validate
Author: Mitchel Vonk  
Created on: 25-03-2025  
Last edited on: 25-03-2025  
Last edited by: Mitchel Vonk  

## Introduction
Since we are making a match-3 game, we need a way of detecting when a valid match is being created.
I came up with two idea's, one allowing for more complex shapes, the other only straight lines.

## Idea One: Complex
The first idea I came up with was one that would allow to detect complex shapes. These complex shapes in the match-3 field could then be constructed as a connection tree. After the initial construction, the tree could be transposed such that the bottom-left icon is always the root. this Ensures an easy way of equality checks between the what's in the field and predefined allowed shapes.

## Idea Two: Straight Lines

***