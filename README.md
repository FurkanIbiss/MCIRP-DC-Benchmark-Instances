# MCIRP-DC Benchmark Instances

This repository contains benchmark instances for the Multi-Compartment Inventory Routing Problem with Dedicated Compartments (MCIRP-DC).

## Problem

A homogeneous fleet with product-specific compartments serves customers over multiple periods. The objective is to minimize travel distance while meeting demand and respecting storage, compartment, and route-length limits.

The study considers single-delivery and multiple-delivery variants.

## Associated manuscript

An Adaptive Large Neighborhood Search-Based Matheuristic for the Multi-Compartment Inventory Routing Problem with Dedicated Compartments

Furkan İbiş, Ceren Gültekin, Ömer Berk Ölmez, Ali Ekici, Okan Örsan Özener, and İhsan Yanıkoğlu.

The manuscript is unpublished; publication metadata will be updated when available.

## Benchmark set

The instances folder contains 90 text files. The manuscript describes 10 instances for each combination of 25, 50, or 100 customers and 3, 5, or 7 periods.

Files follow the pattern `customers_periods_instance.txt`; for example, `25_3_1.txt` denotes instance 1 with 25 customers and 3 periods. The original instance files are provided in the `instances/` directory without modification.

## Repository structure

- `instances/`: benchmark instance text files
- `README.md`: overview and citation information
- `LICENSE`: Creative Commons Attribution 4.0 International license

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

### Random seed and numerical precision

Instances are generated using Java's `java.util.Random`
with a deterministic instance-specific seed:

`seed = (100 + n) * T + k`

where:

- `n` is the number of customers.
- `T` is the number of periods.
- `k` is the instance index, ranging from 1 to 10.

For example, the seed used for `25_3_1.txt` is 376.

Customer coordinates are independently sampled from a uniform
distribution over [0, 100) along each axis, while the depot
is located at (50, 50).

Distances are calculated using the Euclidean distance metric
and stored with four decimal places.

Demand values, initial inventories, capacity parameters, and
the maximum route length are stored with two decimal places.

All numerical values use a period as the decimal separator.

For each instance, a single random number generator is initialized with the instance-specific seed and used sequentially to generate customer coordinates, demand values, and initial inventories, in that order.

## Instance file format

Each instance is stored as a plain-text file containing
whitespace-separated numerical values. The file does not
contain column headers or textual labels.

The data are stored sequentially in the following order:

| Block | Description | Dimensions |
|---|---|---|
| 1 | Number of customers (`n`) | 1 |
| 2 | Number of products (`m`) | 1 |
| 3 | Number of periods (`T`) | 1 |
| 4 | Distance matrix | (n+1) x (n+1) |
| 5 | Customer demand values | (n*m) x T |
| 6 | Customer storage capacity | 1 |
| 7 | Initial inventories | n x m |
| 8 | Compartment capacity | 1 |
| 9 | Maximum route length | 1 |

### Distance matrix

The distance matrix contains the Euclidean distances between
all nodes, including the depot.

Node 0 represents the depot, and nodes 1 through n
represent the customers.

Rows and columns follow the same node ordering.
The matrix is symmetric, with zero diagonal entries.

Customer coordinates are not explicitly stored in the
instance files. The precomputed distance matrix is provided
instead.

### Demand values

The demand block contains n*m rows, each containing T
demand values.

Rows are ordered first by customer and then by product.
Columns correspond to consecutive periods.

For example, for an instance with three products:

- Row 1: Customer 1, Product 1
- Row 2: Customer 1, Product 2
- Row 3: Customer 1, Product 3
- Row 4: Customer 2, Product 1

This ordering continues until all customer-product pairs
have been included.

### Customer storage capacity

A single numerical value specifies the storage capacity
applicable to every customer-product pair.

This value is 40.00 for all benchmark instances.

### Initial inventories

The initial inventory block contains n rows and m columns.

Each row corresponds to a customer, and each column
corresponds to a product.

### Compartment capacity

A single numerical value specifies the capacity of each
dedicated vehicle compartment.

This value is 12.00 for all benchmark instances and applies
individually to every product-specific compartment.

### Maximum route length

The final numerical value specifies the maximum permitted
length of a vehicle route.

This value is 300.00 for all benchmark instances.

### Example: 25_3_1.txt

The following table describes the line structure of the
original instance file `25_3_1.txt`.

| Line(s) | Content |
|---|---|
| 1 | Number of customers: 25 |
| 2 | Number of products: 3 |
| 3 | Number of periods: 3 |
| 4-29 | Distance matrix (26 x 26) |
| 30-104 | Demand values (75 x 3) |
| 105 | Customer storage capacity: 40.00 |
| 106-130 | Initial inventories (25 x 3) |
| 131 | Compartment capacity: 12.00 |
| 132 | Maximum route length: 300.00 |

For example, the first three rows of the demand block are:

    2.50 2.95 4.39
    3.26 3.65 2.65
    3.77 2.09 4.47

These rows represent the demands of customer 1 for products
1, 2, and 3, respectively, over the three periods.

The first row of the initial inventory block is:

    1.96 1.42 1.48

These values represent the initial inventories of the three
products at customer 1.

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

The benchmark instances in this repository are licensed under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

See the [LICENSE](LICENSE) file for details.

## Contact

For questions regarding the benchmark instances or the associated research, please contact the corresponding author:

**Ali Ekici**  
Department of Industrial Engineering  
Ozyegin University, Istanbul, Turkey  
Email: ali.ekici@ozyegin.edu.tr

## References

Popović, D., Vidović, M., & Radivojević, G. (2012). Variable neighborhood search heuristic for the inventory routing problem in fuel delivery. *Expert Systems with Applications, 39*(18), 13390–13398. https://doi.org/10.1016/j.eswa.2012.05.064
