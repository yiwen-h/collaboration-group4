# Resource Utilisation Calculator

A lightweight Python script to calculate the utilisation rate of a resource (such as hospital beds, server capacity, or equipment) expressed as a percentage.

## Features

- **Accurate Rates:** Computes precise percentage utilization based on current usage and total capacity.
- **Resource Agnostic:** Works for any quantifiable resource (e.g., hospital beds, storage, seating).

## Getting Started

### Prerequisites

You only need **Python 3.x** installed on your system.

### Installation

1. Clone or download this repository.
2. Save the code into a file named `utilisation.py`.

## Usage

You can import the function or run it directly by defining your variables.

### Code Example

```python
def PERCENTAGE_RATE(used, available):
    """
    Calculate the utilisation rate of a resource.
    
    Args:
        used (int): The amount of the resource currently in use.
        available (int): The total capacity of the resource.
        
    Returns:
        float: The utilisation rate expressed as a percentage.
    """
    return (used / available) * 100

# Example variables
beds_used = 13
beds_available = 28

# Calculate and print the rate
bed_rate = PERCENTAGE_RATE(beds_used, beds_available)
print(f"Resource Utilisation: {bed_rate:.2f}%")
```

### Expected Output

```text
Resource Utilisation: 46.43%
```

## License

This project is open-source and available under the MIT License.
