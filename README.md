# Encoder-Style-Transformer-for-Time-Series-Project
## 📈 Transformer-Based Stock Price Prediction

A deep learning project that applies Transformer architectures to financial time-series forecasting.
The model learns temporal dependencies from historical stock data and predicts future closing prices using self-attention mechanisms.

Unlike traditional statistical models, Transformers can capture long-range dependencies in sequential data, making them powerful for complex financial patterns.

### 🚀 Project Overview

Financial markets generate highly complex and noisy time-series data. Traditional forecasting methods like ARIMA or linear regression often struggle to capture nonlinear dependencies.

This project explores how Transformers — originally designed for Natural Language Processing — can be adapted for time-series forecasting.

The model processes sequences of historical stock features and predicts the future closing price using attention-based representations.

### Key characteristics of this project:

• Sequence-based time-series modeling
• Transformer encoder architecture
• Attention-driven temporal learning
• End-to-end PyTorch implementation
• Visualization of predicted vs actual prices

### 🧠 Model Architecture

The model is a Transformer encoder-based neural network designed for sequential financial data.

**Architecture Flow**

    Input Features
         │
    Linear Projection
         │
    Positional Encoding
         │
    Transformer Encoder Layers
         │
    Fully Connected Layer
         │
    Predicted Stock Price


### Core Components

Input Projection

Transforms raw financial features into the model embedding space.
    
    Linear(input_dim → d_model)
    
    Positional Encoding

Since Transformers do not inherently understand sequence order, positional encodings are added to preserve time information.

    Transformer Encoder

Multiple stacked encoder layers allow the model to learn complex relationships between time steps.

Each encoder contains:

    • Multi-Head Self Attention
    • Feed Forward Network
    • Layer Normalization
    • Residual Connections

Output Layer

Maps the learned representation to a single predicted closing price.

### 📊 Dataset

The dataset consists of historical Tesla (TSLA) stock market data.

Features used:

Feature	Description

            Open	Opening price
            High	Highest price
            Low	Lowest price
            Close	Closing price
            Adj Close	Adjusted closing price
            Volume	Trading volume

The Date column is converted into a normalized timestamp feature to help the model capture temporal structure.

🔄 Data Preprocessing

Several preprocessing steps are applied before training:

1️⃣ Feature Scaling

Standardization is applied to normalize feature distributions.

    StandardScaler()
    
2️⃣ Sequence Generation

The model learns from sliding windows of historical data.
    
    Sequence Length = 60

Meaning:

Past 60 days → Predict next closing price

3️⃣ Train-Test Split

    80% Training
    20% Testing
    
⚙️ Training Configuration

Parameter	Value

    Sequence Length	60
    Embedding Size	64
    Transformer Layers	4
    Attention Heads	2
    Dropout	0.1
    Batch Size	128
    Epochs	20
    
📉 Loss Function

The model uses Huber Loss, which is robust to outliers compared to MSE.

    HuberLoss()

Huber loss behaves like:

• MSE for small errors
• MAE for large errors

This makes it suitable for noisy financial data.

🧮 Optimizer & Learning Rate Scheduling

Optimizer used:

    AdamW

Learning rate scheduling strategy:

1️⃣ Linear Warmup
2️⃣ Cosine Annealing

This improves stability during training and prevents early divergence.

### 📊 Results Visualization

After training, the model predictions are compared with actual stock prices.

Actual vs Predicted Price Plot

The visualization helps analyze:

    • Prediction trend accuracy
    • Model lag
    • Over/under-fitting patterns

🧑‍💻 Technologies Used

Tool	Purpose
PyTorch	Deep Learning Framework
NumPy	Numerical Computing
Pandas	Data Processing
Scikit-learn	Data Scaling
Matplotlib	Visualization

📂 Project Structure

    Transformer-Stock-Prediction
    │
    ├── transformer_stock.ipynb
    ├── TSLA.csv
    └── README.md

### 🔮 Future Improvements

Several directions can significantly improve performance:

• Multi-step forecasting
• Feature engineering with technical indicators
• Attention visualization
• Probabilistic forecasting
• Hybrid models (Transformer + LSTM)

### 📚 Key Learning Outcomes

This project demonstrates:

• Applying Transformers to time-series forecasting
• Building a custom PyTorch training pipeline
• Handling sequential financial data
• Implementing learning rate scheduling strategies

### 📜 License

This project is open-source and available under the MIT License.
