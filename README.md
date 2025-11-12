# 🧠 Vision Transformer for Real-Time Candlestick Detection

A deep learning project inspired by Nicholas Renotte’s tutorial, implementing a **Vision Transformer (ViT)** from scratch to **detect candlestick patterns** in stock trading charts in **real time**.  
The model identifies **five distinct trading candlestick formations** — *Doji, Bullish Engulfing, Bearish Engulfing, Morning Star,* and *Evening Star* — directly from live stock dashboards.

---

## 🚀 Project Overview

This project demonstrates the end-to-end workflow of developing a **Vision Transformer architecture** tailored for **image-based financial pattern recognition**.  
It includes:
- Building and training the ViT model from scratch using PyTorch.  
- Implementing **CutMix** and **MixUp** augmentations for robust learning.  
- Deploying a **real-time prediction system** connected to a **Plotly dashboard** to identify candlestick patterns on live market data.

---

## 📊 Key Features

- 🧩 **Custom Vision Transformer (ViT)** architecture built entirely from scratch in PyTorch.  
- 🧠 **Five-class classification** for major candlestick patterns (Doji, Morning Star, Evening Star, Bullish Engulfing, Bearish Engulfing).
- ⚡ **Real-time pattern detection** directly from screen captures of live trading dashboards.  
- 🖥️ **Lightweight inference pipeline** that runs smoothly on CPU hardware without requiring a dedicated GPU.  
- 📈 **Interactive visualization** via Plotly and Dash for live prediction feedback.

---

