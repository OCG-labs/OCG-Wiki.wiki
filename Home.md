## Overview

Welcome to the OCG-Wiki wiki! Below you will find various step-by-step tutorials for employees.

## 📄 Anomalous Alerts for Analytics

Set up custom alerts for [google analytics](https://analytics.google.com/)

### 🚀 Getting Started

* Login to [Google Analytics](https://analytics.google.com/) account
* Navigate to **Home** section.

<img width="1893" alt="analytics-home" src="https://github.com/OCG-labs/OCG-Wiki/assets/121247975/3a768ff9-3521-465e-8b42-e635d8da1b7b">

* Scroll down to **Insights & Recommendations**
* Click on **View all insights**

<img width="1889" alt="analytics-insight" src="https://github.com/OCG-labs/OCG-Wiki/assets/121247975/526e5985-540f-4890-8dd7-af55fe0f7a8d">

* Click on **Create** to make a new alert
* Apply all custom alert suggestions under their anomalous triggers. Details on an anomalous detection [here](https://support.google.com/analytics/answer/9517187?hl=en).

<img width="1890" alt="analytics-custom-insights" src="https://github.com/OCG-labs/OCG-Wiki/assets/121247975/646c7ad8-5ca5-489b-9fe6-ff4b92d4d7f1">

## ChatGPT Integration w/ Vtiger

Exploring the financial needs and implementation uses of ChatGPT API along with OCG's current use of Vtiger as a CRM.

### Tokens

Tokens are pieces of words. For every generated 750 words, 1,000 tokens are generated. Language models can use the [Batch API](https://github.com/OCG-labs/OCG-Wiki/wiki#batch-api) for discount prices at the cost of speed.

### Pricing

OpenAI API can utilize multiple models each with different capabilities and price points. Prices can be viewed in units of either per 1M or 1K [tokens](https://github.com/OCG-labs/OCG-Wiki/wiki#tokens). This paragraph is about 35 tokens:

"Exploring the depths of space, scientists uncover mysteries beyond imagination, revealing the wonders of distant galaxies and the secrets of the universe."

#### GPT-4 Turbo

![gpt4-api-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/0119e58b-a919-4078-be98-274bf1a0a231)

#### GPT-4

![gpt4-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/3ead5ed9-44d0-4211-a0bb-d6aac0de3f23)

#### GPT-3.5 Turbo

![gpt3 5-turbo-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/7577fec2-d593-4deb-8099-81fee40c8c07)

#### Assistants API

![assistant-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/2a40351d-fe6a-46b5-b37b-78ec08e98a05)

#### Image Models

![image-model-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/b1cf9f4d-63a2-4e68-8fbf-ebf9e0ae3724)

#### Audio Models

![audio-model-pricing](https://github.com/OCG-labs/OCG-Wiki/assets/121247975/d415e26a-5d13-4f62-b62d-8d94898afe5b)

### Getting Started

**ChatAPI Integration**

* Choose a chat API that would suit OCG's needs for both quality and financial needs. [API documentation](https://platform.openai.com/docs/overview)

**Vtiger API Integration**

* Utilize the Vtiger API to interact with relevant CRM data (client data). [API documentation](https://vtap.vtiger.com/vtap-tools/api-designer)

**Integration Logic**

* Develop logic to allow for Vtiger data to interact with chat to produce content.

**Authentication and Security**

* Consider appropriate security measures to keep API keys secure.

### Batch API

This API is a option for Open AI language models and will return completions within 24 hours at a 50% discount. Learn more here: [Batch API Info](https://platform.openai.com/docs/api-reference/batch/create)

### OpenAI Playground
