# 🏙️ Coders of Delhi — Page Recommendation System

Coders of Delhi is a social-graph–based **page recommendation system** designed to analyze relationships, interests, and community interactions among programmers in Delhi. The goal is to predict **which pages a user might like**, based on:

* Users with **similar liked pages**
* Shared interests within the network
* Social graph behavior patterns

The project uses a detailed JSON dataset containing **30 users** and **27 tech-related pages**, forming a realistic social network.

---

## 📂 Dataset Structure

The dataset contains two sections:

### **👤 Users**

Each user has:

```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3, 4, 5, 6],
  "liked_pages": [101, 102]
}
```

### **📄 Pages**

Each page has:

```json
{
  "id": 101,
  "name": "Python Developers"
}
```

---

##  How the Recommendation System Works

### ✔ 1. Load the JSON data

The program reads all users and pages from the `massive_data.json` file.

### ✔ 2. Extract user interests

It builds a dictionary mapping each user to the pages they like.

### ✔ 3. Compare the target user with others

For each other user:

* Find **shared liked pages**
* More shared pages → higher similarity

### ✔ 4. Score recommendations

For every page liked by similar users:

* If the target user hasn’t liked it
* Add score = number of shared pages

This weights the recommendation based on interest similarity.

### ✔ 5. Sort and return recommended pages

Pages with a higher score appear first.

---

##  Technologies Used

* **Python**
* **JSON**
* **Set operations** for interest matching
* **Dictionary scoring** for recommendations
* **Sorting algorithms** for ranking

---

##  Example Output

For target user **User ID = 1**, the result appears as:

```
[(page_id, score), (page_id, score), ...]
```

Higher score = more accurate recommendation.

---

##  Pages Included in the Dataset

Examples:

* Python Developers
* Data Science Enthusiasts
* AI & ML Community
* Cloud Computing Pros
* Game Developers
* DevOps Engineers
* Cybersecurity Experts
* AR/VR Creators
* Women in Tech

These cover a wide range of modern technology domains.

---

##  Project Purpose

###  To determine **which pages a person in the Coders of Delhi community is most likely to enjoy**, based on shared interests with other users.

This simulates how major platforms (Facebook, LinkedIn, Instagram) recommend content.

