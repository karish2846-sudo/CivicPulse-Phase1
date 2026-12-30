# CivicPulse – Design Update v2

**Project:** CivicPulse – Service Analytics Platform  
**Release:** 2.0  
**Date:** 30 December 2026

## 1. Volume Forecast

In Release 2.0, I worked on creating a 14-day forecast of service requests for the 21 sites.

The forecast covers 1 November to 14 November 2026. It uses past service request data from November 2025 to October 2026.

I used a baseline method to estimate the number of requests for each site and priority (P1, P2 and P3).

The forecast contains 882 records. I also checked the output to make sure there are no missing values, negative forecasts or duplicate records.

The baseline testing gave an overall MAE of approximately 0.716 requests. This is an initial result, and the forecasting method can be improved further.

## 2. Resolution-Time Model

The next part of the project is to work on a model that can estimate how much time a service request may take to complete.

The model will use past completed requests to understand resolution patterns.

Some details that may be useful for this model are:

- Site where the request was raised.
- Type of service request.
- Priority of the request.
- Date and time when the request was raised.
- Day of the week.

The model will try to estimate the expected resolution time in hours.

I will use historical data to test the model and compare its predictions with actual completion times. I will also check how well it performs for different priorities.

This model is part of the planned work and has not been developed or tested yet.

## 3. Out of Scope

For this release, I will not include the following:

- Weather information, because its use has not been agreed with the client.
- Technician scheduling or automatic assignment.
- Personal details such as resident names and mobile numbers.
- Data from external sources without approval.
- Automatic decisions based only on model predictions.
- Final penalty calculations until the contract details are confirmed.

Any new features will be considered only after proper review.

## Review Status

The design update has been prepared and checked as part of the project work.

**Document status:** Prepared  
**Self-review:** Completed  
**Mentor/client approval:** Pending