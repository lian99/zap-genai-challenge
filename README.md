# Zap GenAI Challenge – Product Deduplication

## Overview
A GenAI-powered solution for deduplicating e-commerce products with inconsistent naming (Hebrew/English) and displaying the lowest price to customers.

## The Problem
E-commerce platforms like Zap aggregate products from multiple sellers. The same product often appears with different names:
- `Samsung Galaxy S23` / `סמסונג גלקסי S23` / `SAMSUNG S23`

This creates a poor customer experience and makes price comparison difficult.

## Results
- **70 listings → 14 unique products** (80% reduction)
- Correctly matched Hebrew ↔ English product names
- Validated on real product data from zap.co.il

## Approach
1. **Sample Data Creation** – Built a realistic bilingual dataset simulating Zap's product catalog
2. **Exploratory Analysis** – Understanding duplication patterns and why fuzzy matching fails
3. **GenAI Deduplication** – Using Claude to semantically match products across languages
4. **Results & Validation** – Before/after comparison with lowest price selection
5. **Approach Comparison** – Fuzzy matching vs LLM (with accuracy comparison)
6. **Real Zap Data Test** – Validated pipeline on actual product listings from zap.co.il
7. **Interactive Search Demo** – Bilingual product search with best price lookup
8. **Scale & Production Considerations** – Architecture for Zap's full catalog

## Quick Start
```bash
pip install -r requirements.txt
cp .env.example .env
# Add your Anthropic API key to .env
jupyter notebook solution.ipynb
```

## Project Structure
```
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── data/
│   ├── sample_products.csv          # Input: 70 product listings
│   └── deduplicated_catalog.csv     # Output: 14 unique products
└── solution.ipynb                   # Main notebook with full pipeline
```

## Tech Stack
- Python, Pandas, Matplotlib
- Anthropic API (Claude Haiku)
- Jupyter Notebook
