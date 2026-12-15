# QuickDrop Rule-Based Delivery Chatbot

An interactive customer support chatbot for a delivery app, built in Python using regular expressions (`re`) and basic NLP text preprocessing.

## Overview
QuickDrop Support Chatbox simulates a real-world delivery support assistant that classifies user queries into intents and returns helpful responses across four core support areas, with graceful fallbacks for unrecognized inputs.

## Supported Conversation Topics
1. **Order Tracking & Delivery Status:** Live order status, ETAs, delays, and delivery partner updates.
2. **Payments, Refunds & Promo Codes:** Refund timelines, payment deductions, and coupon/voucher troubleshooting.
3. **Missing, Wrong or Damaged Items:** Reporting missing, incorrect, or spilled/damaged items for review.
4. **Account, Addresses & Drop-off Notes:** Managing saved addresses, landmarks, contactless/doorstep instructions, and profile contact details.

## NLP & Pattern-Matching Pipeline
- **Text Preprocessing:** Lowercasing, contraction expansion (`can't` → `can not`, `where's` → `where is`), punctuation cleanup, and tokenization.
- **Regex Matching:** Word-boundary patterns (`\b...\b`) to prevent partial substring false positives.
- **Negation & Intent Scoring:** Checks nearby negation tokens (`no`, `not`, `never`, `without`) and scores matching patterns to select the strongest intent.
- **Fallback Handling:** Rotates helpful fallback prompts when no rule matches.

## Tech Stack
- Python 3 (`re`, `random`)
- Google Colab / Jupyter Notebook

## How to Run
1. Open `delivery_chatbot.ipynb` in Google Colab (using the **Open in Colab** badge at the top of the notebook) or locally in Jupyter.
2. Run the code cell and enter your support questions at the `You:` prompt.
3. Type `help` to view supported topics or `exit` to close the chat.
