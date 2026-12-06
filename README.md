# Simple Interest Calculator

## Project Overview

A simple Bash-based tool that calculates **Simple Interest** given a principal amount, rate of interest, and time period.

## What is Simple Interest?

Simple Interest is a method of calculating interest on a principal amount for a given time period at a given rate. It does not compound — interest is computed only on the original principal.

**Formula:**

```
Simple Interest (SI) = (Principal × Rate × Time) / 100
```

Where:
- **Principal (P)** – The initial amount of money
- **Rate (R)** – Annual interest rate (in percentage)
- **Time (T)** – Time period (in years)

## Features

- Interactive command-line interface
- Accepts user inputs for principal, rate, and time
- Instantly computes and displays the simple interest
- Lightweight — requires only a Bash shell

## Files

| File | Description |
|------|-------------|
| `simple-interest.sh` | Bash script to calculate simple interest |
| `LICENSE` | Apache 2.0 License |
| `CODE_OF_CONDUCT.md` | Community code of conduct |
| `CONTRIBUTING.md` | Contribution guidelines |

## Usage

```bash
bash simple-interest.sh
```

You will be prompted to enter:
1. Principal amount
2. Rate of interest (% per year)
3. Time period (in years)

The script then outputs the calculated Simple Interest.

## Example

```
Enter the principal amount: 1000
Enter the rate of interest (per year): 5
Enter the time period (in years): 3
Simple Interest = 150
```

## License

This project is licensed under the [Apache 2.0 License](LICENSE).

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).
