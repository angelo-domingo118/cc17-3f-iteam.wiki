# 🚀 AI-Powered Educational Tool for High School and College Students

*([📊 View PPT version](https://www.canva.com/design/DAGQLGAc68k/aXnbq5uw-SDO1pgb4jdwRQ/edit?utm_content=DAGQLGAc68k&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton))*

## 📚 I. Introduction

### 🎓 Project Title
**AI-Powered Educational Tool for High School and College Students**

### 🌍 Chosen UN SDG
**UN SDG 4: Quality Education** – Ensure inclusive and equitable quality education and promote lifelong learning opportunities for all.

### 🔍 Problem Statement
> Access to quality education in underserved regions, such as the Philippines, is significantly limited due to overcrowded classrooms, undertrained teachers, and insufficient learning materials. Current solutions are often expensive and inaccessible to students who need them most. Our app addresses this issue by using free AI tools to generate personalized study materials, empowering students to study more effectively and efficiently, regardless of their background or resources.

---

## 👥 II. Target Users and Scope

### 🎯 Target Users
- **Primary Users:** High school and college students from underserved regions, especially those with limited access to educational resources.

#### 👧 Persona 1: Maria
- High school student in a rural area
- Struggles with access to study resources
- Needs help organizing study materials

#### 👨‍🎓 Persona 2: John
- College student studying engineering
- Uses the app to create flashcards and quizzes
- Reviews during his commute

### 📱 Application Scope
> The app is a lightweight Android app focused on core functionalities—quiz generation, study notes, and flashcard creation—designed for students needing additional learning support. The focus will be on delivering a functional and user-friendly tool within a realistic development timeframe.

---

## 💡 III. Idea / Concept (SMART Guideline)

### 🎯 Specific Goal
> The app will help students in underserved areas access personalized study materials, reducing learning disparities caused by a lack of resources.

### 📊 Measurable Outcomes
1. **Benchmark 1:** Track average time spent per user session to gauge engagement.
2. **Benchmark 2:** Monitor the number of AI-generated study aids (quizzes, notes, flashcards) created weekly.
3. **Benchmark 3:** Collect user feedback on improved academic performance and content retention.

### ✅ Achievable Objective
> Given the reliance on free, scalable APIs (Groq and Gemini) and using Android as the platform, the development team can realistically achieve the core features (quiz generation, study notes, and flashcards) within the proposed timeline using free tools and libraries.

### 🌟 Relevance to SDG 4
> This app aligns with SDG 4 by making quality, personalized education accessible to students in regions where resources are scarce. It addresses educational inequalities by giving students tools that help them study more effectively, even without access to expensive tutors or materials.

---

## 🛠️ IV. Features (User Story Format)

1. 📝 **User Registration**  
   As a user, I should be able to register using my personal information to create a personalized account for securely accessing my study materials across devices.

2. 🔐 **User Login**  
   As a user, I should be able to log in with my username and password to access all previously generated study materials, quizzes, and flashcards.

3. ❓ **Quiz Generation**  
   As a user, I should be able to generate multiple types of quizzes, including multiple-choice, true/false, and fill-in-the-blank questions, from uploaded course materials. I should also be able to customize the difficulty level on a scale of 1-10.

4. 📓 **Study Notes Generation**  
   As a user, I should be able to upload course materials (text, PDFs, or images) and receive concise, structured study notes. Additionally, I should be able to convert these notes into simple mind maps for visual learners.

5. 🗃️ **Flashcard Creation**  
   As a user, I should be able to generate flashcards from my uploaded content, using a swipe-based interface to navigate through them. The app should apply a spaced repetition algorithm to optimize the review of flashcards over time.

6. 📤 **Content Input Methods**  
   As a user, I should be able to upload content using various input methods such as text input, PDF and image uploads (with Optical Character Recognition for text extraction), and voice recording with speech-to-text conversion.

7. 📂 **Organizational Structure**  
   As a user, I should be able to organize my study materials into Notebooks for different subjects, with sections and pages within those notebooks. I should also be able to tag my materials for easy cross-referencing and retrieval.

8. 📈 **Progress Tracking**  
   As a user, I should be able to track my study progress visually with progress bars for each subject. The app should also show weekly study time statistics and award achievement badges for reaching study goals.

9. 🔄 **Offline Mode**  
   As a user, I should be able to download essential study materials for offline access. The app should sync my progress when I reconnect to the internet and allow me to continue quizzes and flashcards in offline mode.

---

## 🔄 V. CRUD Features

Our application implements comprehensive CRUD (Create, Read, Update, Delete) operations to ensure a dynamic and user-friendly experience. Below is a detailed breakdown of these operations across various features:

### 🆕 Create Operations
- 👤 **User Registration:** Create new user accounts
- ❓ **Quiz Generation:** Create new quizzes based on uploaded materials
- 📝 **Study Notes:** Generate new study notes from course content
- 🗃️ **Flashcards:** Create new flashcard sets

### 👀 Read Operations
- 🔐 **User Login:** Retrieve user data for authentication
- 📚 **View Study Materials:** Access generated quizzes, notes, and flashcards
- 📊 **Progress Tracking:** Read and display study progress and statistics

### ✏️ Update Operations
- 👤 **Edit User Profile:** Modify personal information
- 🔧 **Customize Study Materials:** Adjust difficulty levels of quizzes
- 📂 **Organize Content:** Update notebook structure and tags
- 📈 **Progress Updates:** Modify study goals and track improvements

### 🗑️ Delete Operations
- 🚮 **Remove Study Materials:** Delete outdated or unnecessary quizzes, notes, or flashcards
- 🔄 **Clear Progress Data:** Option to reset progress tracking for a fresh start
- ❌ **Account Deletion:** Allow users to remove their accounts if desired

### 📊 CRUD Implementation Examples

#### 🗃️ Flashcard Feature
| Operation | Description |
|:---------:|-------------|
| 🆕 Create | Generate new flashcard sets |
| 👀 Read   | Review existing flashcards |
| ✏️ Update | Edit flashcard content or difficulty |
| 🗑️ Delete | Remove outdated flashcard sets |

#### 👤 User Profile
| Operation | Description |
|:---------:|-------------|
| 🆕 Create | Register new account |
| 👀 Read   | View profile information |
| ✏️ Update | Modify personal details or preferences |
| 🗑️ Delete | Option to delete account |

> This comprehensive CRUD implementation ensures that our AI-powered educational tool provides a flexible and personalized learning experience. Users can easily manage their content, track their progress, and tailor the app to their specific needs, all while maintaining control over their personal data and learning journey.

---

## 🏆 VI. Competitive Analysis

### 🏢 Existing Solutions
- Quizlet and Chegg provide robust study aids but often require subscriptions.

### 🌟 Unique Selling Proposition
- 💰 **Free API Usage:** The app uses free, high-quality APIs, which keeps development and usage costs low.
- 🤖 **AI-Powered Study Aids:** The app creates tailored study materials without needing advanced machine learning or NLP systems.
- 🌍 **Accessibility for All:** Students from underserved communities, often left behind by paid tools, can use this app to improve their education without financial barriers.

---

## ⏳ VII. Timeline & Milestones

| Week | Milestones |
|:----:|------------|
| 1️⃣ | - Set up Android Studio<br>- Design the app's basic UI<br>- Conduct user interviews and validate features through surveys |
| 2️⃣ | - Implement user registration, login, and basic CRUD functionality<br>- Build out quiz generation based on Groq and Gemini APIs |
| 3️⃣ | - Add study notes generation and flashcard functionality<br>- Enable offline capabilities for flashcards and notes |
| 4️⃣ | - Test the app with beta users<br>- Gather feedback, fix bugs, and finalize the app for deployment |

---

## 🎉 VIII. Conclusion and Impact Statement

> By leveraging cutting-edge AI technology, our app has the potential to bridge the educational gap in underserved regions. Offering free, AI-generated study materials, it democratizes access to personalized learning aids. This tool not only enhances individual academic performance but contributes to the global mission of SDG 4: ensuring inclusive, equitable, and quality education for all. The AI-powered tool will empower students, making learning more accessible, personalized, and effective, regardless of their geographic or socioeconomic background.

---

🙏 Thank you for considering our AI-Powered Educational Tool project! Together, we can make quality education accessible to all! 🌟📚🎓