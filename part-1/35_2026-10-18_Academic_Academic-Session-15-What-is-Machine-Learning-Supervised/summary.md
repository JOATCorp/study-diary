# 35. Academic Session 15 - What is Machine Learning? Supervised vs Unsupervised Learning

- **Session ID:** `171855`
- **Date & Time:** 18 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-18`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1BjarIwgDzTdNoDQMB7uBhI_tQBN2WgWO?usp=sharing

---

## Official LMS AI Summary

### Introduction to Machine Learning

Machine learning is a branch of artificial intelligence where machines learn patterns from data to make predictions or decisions on unknown or new data, similar to how humans learn from experiences and observations throughout their lives.

## What is Machine Learning?

- **Core Concept**: Machine learning trains models from data so they can identify patterns in unknown or new data
- **Human Learning Analogy**: Just as humans learn to walk, talk, read, and write through experience and observation, machines learn from data provided to them
- **Time Compression**: Machine learning compresses years of human experience into data that machines can process, enabling faster learning with higher speed and accuracy
- **Key Advantage**: Instead of waiting 20-30 years to gain experience, a machine can learn from historical data in a fraction of the time

## Real-World Applications of Machine Learning

- **Recommendation Systems**: YouTube recommendations, Netflix movie suggestions, Spotify music recommendations, e-commerce product suggestions
- **Email Systems**: Gmail spam detection that automatically categorizes emails in real-time
- **Transportation & Navigation**: Autonomous vehicles, Google Maps traffic forecasting
- **Computer Vision**: Face recognition systems, iPhone face unlock, photo search in gallery
- **Healthcare**: Cancer detection, medical diagnosis systems
- **Finance**: Sales forecasting, dynamic pricing, flight booking prices
- **Language & Communication**: Speech-to-text, voice typing, auto-completion, auto-correct, language translation
- **Other Applications**: Customer churn prediction, attendance systems, content moderation

## AI, Machine Learning, and Deep Learning Relationship

- **Artificial Intelligence (AI)**: The broadest field encompassing any technology that makes machines solve intelligent problems
- **Machine Learning (ML)**: A subset of AI where machines specifically learn patterns from data
- **Deep Learning (DL)**: A subset of ML involving neural networks
- **Hierarchy**: Every deep learning model is an ML model, but not every ML model is a deep learning model

## Traditional Programming vs. Machine Learning

### Traditional Programming (Rule-Based Systems)
- **Approach**: Humans write explicit rules to generate outputs
- **Limitation**: Fails when patterns are subjective or context-dependent
- **Example**: "If marks ≥ 40, pass; else fail" ignores context like subject performance
- **Advantage**: Guarantees consistent output for rule-based inputs
- **Problem**: Cannot capture intelligence or context; fails with slight variations

### Machine Learning
- **Approach**: Patterns are learned from data rather than explicitly programmed
- **Advantage**: Handles complex, subjective tasks better than rule-based systems
- **Pattern Learning**: ML learns similar patterns, not exact matches, enabling better generalization
- **Limitation**: May not always guarantee correct predictions
- **Example**: Spam detection learns from millions of emails to identify new spam patterns rather than checking for specific words

### False Positives and False Negatives
- **False Positive**: System predicts positive when the actual answer is negative (e.g., marking a genuine email as spam)
- **False Negative**: System predicts negative when the actual answer is positive (e.g., missing actual spam emails)

## Machine Learning Pipeline (Workflow)

The typical steps for solving any ML problem:

1. **Problem Understanding**: Clearly define the business problem to be solved
2. **Data Collection**: Gather relevant data from various sources
3. **Data Cleaning & Preprocessing**: Handle missing values, remove duplicates, ensure data consistency, and format data for analysis
4. **Model Training**: Train the machine learning model on prepared data
5. **Testing & Evaluation**: Evaluate model performance on test data to identify strengths and weaknesses
6. **Improvement & Optimization**: Refine the model based on evaluation results
7. **Deployment & Monitoring**: Deploy the model to production and continuously monitor performance

## Train-Test Split

- **Importance**: Data must be split before training to ensure fair evaluation
- **Standard Practice**: 80% training data, 20% testing data
- **Reason**: Using the same data for training and testing is unfair because the model has already seen the patterns
- **Analogy**: Similar to a student studying questions in class and then being tested on the exact same questions—it doesn't test true knowledge

## Supervised Learning

**Definition**: Machine learning approach where training data contains both input features and labeled outputs (target variables)

### Components
- **Features**: Input variables used for prediction (e.g., study hours, attendance)
- **Target/Label**: Output class or variable to predict (e.g., pass/fail)
- **Data Format**: Each record includes both features and the corresponding label

### Types of Supervised Learning Problems

#### Classification
- **Binary Classification**: Two possible output classes
  - Examples: Spam/Not Spam, Pass/Fail, Cancer/Not Cancer, Adult/Child
- **Multi-Class Classification**: More than two possible output classes
  - Examples: Image categorization (dog, cat, rabbit), fruit classification (apple, orange, banana)

#### Regression
- **Definition**: Predicting continuous numerical values rather than categories
- **Examples**:
  - House price prediction
  - Oil price prediction
  - Sales forecasting
  - Customer churn prediction (predicting likelihood as a value)

## Unsupervised Learning

**Definition**: Machine learning approach where training data has no labels or target variables; the model discovers patterns and groups on its own

### Key Characteristics
- **No Target Label**: Data contains only input features without predefined outputs
- **Outcome**: Groups, patterns, or structure discovered by the model itself
- **Self-Definition**: The model creates its own definition of similarity between items

### Types of Unsupervised Learning Problems

#### Clustering
- **Purpose**: Grouping similar items together
- **Examples**:
  - **Customer Segmentation**: Grouping users by behavior (new users, high-paying users, low-paying users) to tailor notifications and offers
  - **Product Grouping**: Categorizing similar products together for recommendations
  - **Image Clustering**: Organizing images by similarity

#### Anomaly Detection
- **Purpose**: Identifying unusual patterns that deviate from normal trends
- **Definition**: Detecting anything that is away from the expected pattern
- **Examples**:
  - Fraudulent transactions
  - Hacking-related activities
  - Unusual user behavior
  - System failures
