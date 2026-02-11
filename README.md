# Learn2Drive

Socially compliant adaptive cruise control using Social Value Orientation (SVO) and LSTM.

This repository contains the official PyTorch implementation for the paper:

**Learn2Drive: A neural network-based framework for socially compliant automated vehicle control**  
Yuhui Liu, Samannita Halder, Shian Wang, Tianyi Li  
*IEEE Transactions on Intelligent Transportation Systems* (under review)

## Overview

The code implements an LSTM-based longitudinal controller for automated vehicles (AVs) that explicitly incorporates Social Value Orientation (SVO).  
The AV balances its own energy efficiency (egoistic) and the traffic flow stability of following human-driven vehicles (altruistic) via the SVO parameter φ ∈ [0, π/2].

Key components:
- Physics-informed training with IDM follower simulation
- SVO-weighted utility in the loss function
- Closed-loop simulation on ARED ring experiment data

## Requirements

- Python 3.8+
- PyTorch 2.0+
- numpy, pandas, matplotlib

```bash
pip install torch numpy pandas matplotlib
