# IPOS LOGISTIC MODE

## Table of Content

- [Logistic Warehouse Format](#logistic-warehouse-format)

- [Arrivals of goods](#arrivals-of-goods)

- [Warehouse Movements](#warehouse-movements)

- [Goods departures](#goods-departures)


## Logistic Warehouse Format

The logistics warehouse is divided into 3 zones:

1. Goods receiving area.
2. Logistic area. (Where the products are stored)
3. Goods dispatch area.

## About Logistic area.

This area is divided into : (Areas, Lanes, Bays and Locations).

(Imagine a sudoku board with 9 squares, each square representing a shelf)

- Area represents a large zone where multiple shelves are located, where boxes of products can be placed.
- Lane represents a specific row of shelves within that area.
- Bay represents a specific column of shelves.
- Location represents a specific position on a particular shelf (which is located on a bay/lane and in an area).

## About boxes of products

There exists two types of boxes : (UDC & UDS)

- The UDCs are the boxes in which the merchandise is placed upon goods arrival and stored in the shelves of the warehouse.

- The UDS boxes are packing lists where the desired products to be delivered are listed.

## About UDC Configuration

### UDC Type

- Divisible : UDCs of this type can be divided into smaller parts to facilitate handling and storage.

- Indivisible : UDCs of this type cannot be divided and contain products that must be handled or stored as whole units.

### UDC Content

- Single Size : UDCs of this type contain products of a single size or variant.
- Multiple Sizes : UDCs of this type contain products of different or varied sizes.
- Multiple Products : UDCs of this type contain multiple distinct products.
- Extra Products : UDCs of this type contain products not listed in the described goods receipt.


## Processes

### Arrival of goods Process

When the truck arrives, there's a list of products inside it. Creating a goods receipt based on this list initiates the workflow. Subsequently, jobs are generated for workers, who receive instructions on their devices.

At the start of a job, the UDC (Unit Data Code) where the products will be placed needs to be scanned. Once that UDC is filled, another one is scanned, and this process continues until no more products need to be added. Only then are the UDCs transported to designated storage locations. Here, the location on the shelf (marked with a barcode) is scanned, and then the process is finalized.

When the job is completed, the Logistic section in the BackOffice displays the UDCs with their respective quantities alongside their locations.

### Warehouse Movements Process

### Goods departures Process