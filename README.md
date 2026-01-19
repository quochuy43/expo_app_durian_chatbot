# Durian Consultant - AI System for Identifying and Analyzing Durian tree diseases, providing solutions and treatment procedures for healthy tree

An **AI-powered system for identifying and analyzing durian tree diseases**, providing **treatment solutions, care procedures, and market information** to support durian farmers and consumers.

This project integrates **Computer Vision**, **AI Chatbot (RAG)**, and **Speech-to-Text** technologies into a **mobile application + backend system**, aiming to help farmers detect diseases early, reduce crop losses, and optimize farming decisions.

---

## Project Overview

Durian is a high-value agricultural product but is vulnerable to many diseases such as fruit rot, leaf blight, anthracnose, and mealybugs. Traditional disease diagnosis relies heavily on experience or experts, which is often **costly, time-consuming, and unavailable on-site**.

**Durian Consultant** was developed to solve this problem by:

* Automatically detecting durian diseases from images
* Providing intelligent treatment and care advice via chatbot
* Supporting voice-based interaction for farmers
* Supplying weather forecasts and real-time durian prices

---

## Key Features

### Disease Identification via Images

* Users take photos of durian leaves, stems, or fruits
* The system analyzes images and identifies:

  * Disease type
  * Severity level
  * Recommended treatment procedures
* Helps detect diseases early to reduce yield loss

### Agricultural Advisory Chatbot

* Conversational Q&A interface
* Provides:

  * Disease treatment guidance
  * Preventive care instructions
  * General durian farming knowledge
  * Market and price information
* Built with **Retrieval-Augmented Generation (RAG)** for accurate, domain-specific answers
* <img width="975" height="694" alt="image" src="https://github.com/user-attachments/assets/fa901e10-9dca-4e47-bcf4-865e558fda33" />


### Voice Interaction (Speech-to-Text)

* Farmers can describe tree conditions using voice
* Voice input is converted to text and processed by the system
* Improves usability for non-technical users

### Weather & Market Integration

* Weather API integration for:

  * Current and future weather forecasts
  * Better planning for crop care
* Real-time durian price updates

---

## 🛠 Technologies Used

### Backend

* **Python, FastAPI**
* **AI / ML**:

  * Computer Vision: **YOLO11n-cls** (disease classification)
  * Speech-to-Text: **Whisper**
  * Chatbot: **Large Language Model + RAG**
  * Frameworks: **LangChain, LangGraph, Langsmith**
* **Database**: **MongoDB, QDRant**
* **Dataset**: **https://huggingface.co/datasets/quochuy6543/durian_audio_updated_v**
* **APIs**:

  * Weather API
  * Market price API

---

### Frontend (Mobile App)

* **Expo / React Native**
* User-friendly mobile interface
* Features:

  * Upload or take photos to detect diseases
  * Chatbot interaction (text & voice)
  * Weather and price display
  * Post articles or interact with others on the durian community

🔗 Frontend Repository:
[https://github.com/quochuy43/main_expo_app_durian_chatbot](https://github.com/quochuy43/main_expo_app_durian_chatbot)

---

## Authors

* **Lê Văn Quốc Huy** (Team leader)
* **Hoàng Tiến Đạt**
* **Trần Bá Đình Lâm**

---

## Video demo
https://drive.google.com/file/d/1uDjHxh2Sq6_pjdh0dWmMlS9j1INNAraw/view?usp=drive_link

---
