# SW Requirement Spec
## 1. INTRODUCTION
A client to analyze cryptocurrency info posted on Twitter.

### 1.1 Purpose
Make investment suggestions based on short-term hype.

### 1.2 Scope
For people who invests or plan to invest in crypto.

### 1.3 Definitions, Acronyms, and Abbreviations
API: Application Programming Interface

## 2. THE GENERAL DESCRIPTION
### 2.1 Product Perspective
Open source web app based on regions and currencies.

### 2.2 Product Functions
Functions as an analyzer to make investment predictions.

## 3. THE SPECIFIC REQUIREMENTS
### 3.1 Functional Requirements
### 3.1.1 Introduction
Should:
- Get inputs (below) from User.
- Get related tweets from Twitter.
- Make sentiment predictions using an appropriate ML algorithm.
- Be able to filter out spam.
- Should be able to present outputs (below) to User.

### 3.1.2 Inputs
- User input for currency selections.
- Region filtering.

### 3.1.3 Outputs
- Possible price jumps/decreases expected for selected currencies.
- Investment suggestions.
- Buy/Sell based on strong suggestions.

### 3.1.4 Security Considerations
- Users should be able to store their exchange API keys securely.
