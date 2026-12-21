# MCIRP-DC Benchmark Instances

> Draft for review: manuscript metadata, exact file format, and license require confirmation before publication.

This repository contains benchmark instances for the Multi-Compartment Inventory Routing Problem with Dedicated Compartments (MCIRP-DC).

## Problem

A homogeneous fleet with product-specific compartments serves customers over multiple periods. The objective is to minimize travel distance while meeting demand and respecting storage, compartment, and route-length limits.

The study considers single-delivery and multiple-delivery variants.

## Associated manuscript

An Adaptive Large Neighborhood Search-Based Matheuristic for the Multi-Compartment Inventory Routing Problem with Dedicated Compartments

Furkan İbiş, Ceren Gultekin, Ömer Berk Ölmez, Ali Ekici, Okan Örsan Özener, and İhsan Yanıkoğlu.

The manuscript is unpublished; publication metadata will be updated when available.

## Benchmark set

The instances folder contains 90 text files. The manuscript describes 10 instances for each combination of 25, 50, or 100 customers and 3, 5, or 7 periods.

Files follow the pattern `customers_periods_instance.txt`; for example, `25_3_1.txt` denotes instance 1 with 25 customers and 3 periods. The original instance files are provided in the `instances/` directory without modification.

## Repository structure

- `instances/`: benchmark instance text files
- `README.md`: overview and citation information

## Instance generation

The benchmark generation procedure is described in Section 5.2 of the associated manuscript and is primarily based on Popović et al. (2012).

### General parameters

| Parameter | Value |
|---|---|
| Map dimensions | 100 × 100 |
| Depot location | Center of the map |
| Customer locations | Randomly distributed across the map |
| Distance metric | Euclidean distance |
| Number of products | 3 |
| Number of compartments per vehicle | 3 |
| Compartment capacity per product | 12 units |
| Storage capacity per customer-product pair | 40 units |
| Maximum route length | 300 units |
| Initial inventory per customer-product pair | Uniform distribution over [0, 3] |

Each vehicle has one fixed-capacity compartment dedicated to each product. Compartment capacities cannot be shared across products.

### Demand generation

Demand varies across customers, products, and periods. Each demand value is generated using the following mixture of uniform distributions:

| Demand distribution | Probability |
|---|---:|
| Uniform [1, 2] | 40% |
| Uniform [2, 3] | 40% |
| Uniform [3, 6] | 20% |

Once generated, demand values are treated as deterministic and known throughout the planning horizon.

Instances with different planning horizon lengths are generated independently. Therefore, instances with the same customer count and instance index but different planning horizons should not be assumed to share the same underlying data.

The exact random seeds, coordinate generation implementation, numerical precision, and rounding conventions have not yet been verified.

## Instance file format

The mathematical problem requires the following input data:

| Symbol | Description |
|---|---|
| `n` | Number of customers |
| `T` | Number of periods |
| `P` | Number of products |
| `d_ipt` | Demand of customer i for product p in period t |
| `I_ip^0` | Initial inventory of product p at customer i |
| `C_ip` | Storage capacity of customer i for product p |
| `Q_p` | Vehicle compartment capacity for product p |
| `L` | Maximum permitted route length |
| `b_ij` | Travel distance between nodes i and j |

The mathematical formulation uses node 0 to represent the depot and nodes 1 through n to represent customers.

The table above describes the mathematical input parameters rather than the physical structure of the text files.

The following file-format details require verification against the original instance files or the corresponding parser:

- Header structure and parameter ordering
- Coordinate representation
- Customer and depot indexing within the files
- Product and period ordering
- Demand and initial inventory data layout
- Representation of storage and compartment capacities
- Distance calculation and rounding conventions
- Field delimiters and numerical precision

A complete file-format specification and an annotated example will be added once these details have been verified.

## Delivery policies

The same benchmark instances can be used to evaluate both delivery policies considered in the associated manuscript.

- **Single Delivery (SD):** Each customer may be visited by at most one vehicle in each period.
- **Multiple Delivery (MD):** Each customer may receive deliveries from multiple vehicles within the same period.

Under both policies, all customer demands must be satisfied without stock-outs, and all storage, compartment, and route-length constraints must be respected.

## Citation

If you use these benchmark instances in your research, please acknowledge this repository and cite the associated manuscript.

Formal citation information, including the publication year, journal, and DOI, will be provided when available.

## Funding

The associated research was supported by the Scientific and Technological Research Council of Turkey (TÜBİTAK) under grant number 119M245.

## License

The dataset license is pending confirmation by the authors.

No specific license or permissions for reuse, modification, or redistribution are asserted at this stage.

## Contact

For questions regarding the benchmark instances or the associated research, please contact the corresponding author:

**Ali Ekici**  
Department of Industrial Engineering  
Ozyegin University, Istanbul, Turkey  
Email: ali.ekici@ozyegin.edu.tr

## References

Popović, D., Vidović, M., & Radivojević, G. (2012). Variable neighborhood search heuristic for the inventory routing problem in fuel delivery. *Expert Systems with Applications, 39*(18), 13390–13398. https://doi.org/10.1016/j.eswa.2012.05.064