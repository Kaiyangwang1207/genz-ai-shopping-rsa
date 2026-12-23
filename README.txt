Data for: The combinational relationships of AI-powered digital assistance on
online shopping experience of Generation Z consumers: A data mining approach

Authors: Guan-Qiang Wang, Lei Xiong, Zhuo-Peng He, Kaiyang Wang, Meng-Chen Zhang
Article: PLOS ONE, https://doi.org/10.1371/journal.pone.0364865
         (the link becomes active when the article is published)
License: CC BY 4.0


1. OVERVIEW

This repository contains the four decision tables used for the rough set
analysis (RSA) in the article. The data come from a face-to-face questionnaire
survey of Generation Z consumers in 12 cities in mainland China, conducted from
mid-November to mid-December 2023 (1856 valid responses).

The ROSE2 software is needed to reproduce the results (see Section 4).


2. FILES

D1.csv       Decision table for perceived autonomy (D1)
D2.csv       Decision table for AI receptiveness (D2)
D3.csv       Decision table for decision-making efficiency (D3)
D4.csv       Decision table for impulse buying behavior (D4)
README.txt   This file


3. STRUCTURE OF THE CSV FILES

- One header row and 1856 data rows. Each row is one respondent.
- Columns X1-X10 are the condition attributes. The last column is the decision
  attribute.
- The respondents are in the same order in all four files, so columns X1-X10
  are identical across the files.
- All values are category codes (1, 2, 3) obtained with the discretization
  scheme in Table 2 of the article, not the original seven-point ratings.
- There are no missing values.
- The files contain no names, contact details, dates, or locations.


4. SOFTWARE

Software: ROSE2 (the results were checked with version 2.0.1.196).
Website: https://fcds.cs.put.poznan.pl/IDSS/software/rose.htm
Reference: Predki B, Slowinski R, Stefanowski J, Susmaga R, Wilk S.
ROSE-software implementation of the rough set theory. International Conference
on Rough Sets and Current Trends in Computing. Springer; 1998. pp. 605-608.
https://doi.org/10.1007/3-540-69115-4_85

The CSV files need to be converted to .isf format before use in ROSE2.

For questions about using the software, please contact Kaiyang Wang
(3250005361@student.must.edu.mo).
