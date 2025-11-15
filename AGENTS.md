# AGENTS.md

## Overview
This document tracks significant changes and improvements made to the RL-Stock project through AI agent assistance.

## Project Description
RL-Stock is a deep reinforcement learning system for automated stock trading simulation. The project uses PPO (Proximal Policy Optimization) algorithm with OpenAI Gym environment to learn trading strategies based on historical stock data from the Chinese stock market.

## Initial Project Setup (2020-03-28)

### Core Components Established
The initial commit established the complete project structure with the following key components:

#### 1. **Reinforcement Learning Environment** (`rlenv/StockTradingEnv0.py`)
- Custom OpenAI Gym environment for stock trading
- **Observation Space**: 19-dimensional feature vector including:
  - OHLC prices (normalized)
  - Volume and amount metrics
  - Technical indicators (PE, PB, PS ratios)
  - Portfolio state (balance, shares held, net worth)
- **Action Space**: Continuous 2D array [action_type, amount]
  - Action type: 0-1 (Buy), 1-2 (Sell), 2-3 (Hold)
  - Amount: 0-1 (percentage of operation)
- **Reward Function**: Binary reward system
  - +1 for profit (net_worth > initial_balance)
  - -100 for loss (strong penalty to encourage profitable strategies)

#### 2. **Data Collection** (`get_stock_data.py`)
- Integration with [baostock](http://baostock.com) API
- Downloads historical K-line data for all Chinese stocks
- Automatic train/test split:
  - Training: 1990-01-01 to 2019-11-29
  - Testing: 2019-12-01 to 2019-12-31
- Fetches 16 financial indicators per stock per day

#### 3. **Training Pipeline** (`main.py`)
- PPO2 algorithm implementation via stable-baselines
- Single stock and multi-stock trading support
- Visualization of trading results with Chinese font support
- Model training with 10,000 timesteps
- Profit tracking across test period

#### 4. **Dependencies** (`requirements.txt`)
- TensorFlow 1.15.2 (GPU support)
- Stable Baselines 2.10.0 (PPO2 implementation)
- OpenAI Gym 0.17.1
- Pandas, NumPy for data processing
- Matplotlib for visualization
- Baostock 0.8.8 for Chinese stock data

### Experimental Results
Initial experiments demonstrated on 1,002 stocks:
- **44.5%** profitable
- **46.5%** break-even
- **9.0%** loss

Single stock example (sh.600036 - China Merchants Bank):
- Initial capital: ¥10,000
- Test period: 20 days
- Final profit: ~¥400 (~4% return)

### Documentation
Comprehensive README.md with:
- Project motivation and background
- Comparison of supervised learning vs. reinforcement learning for trading
- Detailed environment specifications
- Installation and usage instructions
- Experimental validation results
- Academic references

### Visual Assets
Multiple screenshots and charts demonstrating:
- Trading performance over time
- Portfolio profit distribution
- Single stock trading results
- Comparison visualizations

### Font Support
Included Chinese fonts for proper visualization:
- `font/simhei.ttf`
- `font/wqy-microhei.ttc`

### Jupyter Notebook
`vis.ipynb` for interactive data visualization and analysis

---

## AI Agent Contributions

### Session: 2025-11-15
- **Created AGENTS.md**: Established this tracking document to monitor AI-assisted changes
- **Analyzed project structure**: Reviewed initial commit and documented all major components
- **Next Steps**: Future agent sessions will be documented here

---

## Future Improvement Ideas
- [ ] Implement A2C or SAC algorithms for comparison
- [ ] Add more technical indicators to observation space
- [ ] Experiment with different reward functions
- [ ] Implement transaction cost modeling
- [ ] Add risk-adjusted metrics (Sharpe ratio, max drawdown)
- [ ] Create web interface for real-time trading simulation
- [ ] Add portfolio diversification strategies
- [ ] Implement LSTM for price prediction comparison

---

## Notes
- This project is for educational and research purposes only
- Historical performance does not guarantee future results
- Not intended as financial advice
