# Toyota Production Allocation Model

## Project Overview

This project presents a scenario-based Excel decision model inspired by Toyota's semiconductor supply shortage during 2021 and 2022.

The model examines how limited semiconductor capacity could be allocated among four vehicle groups: Corolla, RAV4, Lexus NX, and Land Cruiser.

Three production allocation strategies are compared:

- Financial contribution maximization
- Operational throughput maximization
- Balanced allocation with a minimum service level

## Business Problem

Toyota experienced production disruptions and repeated production-plan adjustments during the global semiconductor shortage.

The decision problem examined in this project is:

> How should limited semiconductor capacity be allocated across vehicle models while considering financial contribution, production volume, and customer waiting times?

## Model Structure

The Excel model evaluates each strategy using the following metrics:

- Produced vehicles
- Total contribution index
- Unmet demand
- Customer waiting burden
- Model-level service rate
- Chip utilization

The base scenario assumes:

- 45,000 available chip points
- Four vehicle groups
- A one-month planning period
- A 30% minimum service rate in the balanced scenario


## Dashboard Preview

![Toyota Production Allocation Dashboard](Dashboard.png)


## Scenario Results

| Scenario | Produced Vehicles | Total Contribution | Unmet Demand | Waiting Burden | Minimum Service |
|---|---:|---:|---:|---:|---:|
| Financial | 31,600 | 2,544,000 | 18,400 | 55,200 | 8% |
| Operational | 38,266 | 2,143,940 | 11,734 | 66,138 | 0% |
| Balanced | 32,615 | 2,499,975 | 17,385 | 55,540 | 30% |

## Recommendation

The balanced plan was selected for the base scenario.

The financial plan generated the highest contribution but allocated only 8% of Corolla demand. The operational plan produced the highest number of vehicles but stopped Lexus NX production.

The balanced plan protected a minimum 30% service level for every vehicle group while keeping total contribution close to the financial optimum.

## Data Transparency

This project combines a real business event with simulated model inputs.

Public Toyota announcements are used to establish the historical case. Model-level backlog demand, semiconductor requirements, contribution indices, and waiting times are simulated for analytical purposes.

The project does not use or claim to represent Toyota's confidential internal data.

## Sources

- [Toyota: Changes to Production Plans for September and October 2021](https://global.toyota/en/newsroom/corporate/36003677.html)
- [Toyota: Production Plans in November 2021](https://global.toyota/en/newsroom/corporate/36192173.html)
- [Toyota: Production Plans in February 2022](https://global.toyota/en/newsroom/corporate/36746022.html)
- [Toyota: January and February 2022 Production Adjustments](https://global.toyota/en/newsroom/corporate/36833227.html)

## Tools Used

- Microsoft Excel
- Scenario analysis
- Resource-allocation modelling
- Management decision analysis

## Project Status

The Excel decision model is complete. Additional documentation and model outputs will be added to this repository.
