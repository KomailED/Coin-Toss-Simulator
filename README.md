# Coin Toss Simulator

A simple Python project that demonstrates the **Law of Large Numbers** through coin toss simulations.

This notebook simulates tossing a fair coin many times and visualizes how the experimental proportion of heads converges to the theoretical probability of 0.5 as the number of tosses increases.

Two different approaches are implemented to show different aspects of the convergence:

- **Approach 1**: Independent experiments – each point on the plot comes from a completely new sequence of tosses.
- **Approach 2**: Cumulative (running) mean – tosses are accumulated progressively, showing smoother convergence.

## Files

- `coin_toss.ipynb` – Main Jupyter Notebook containing the full simulation, explanations, code, and plots.

## Requirements

- Python 3.x
- NumPy
- Matplotlib

You can install the required packages with:

```bash
pip install numpy matplotlib